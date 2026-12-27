---
title: TLS Certificates
sidebar_label: TLS Certificates
sidebar_position: 13
description: Letting the user trust the self-signed certificate of a device, with the tls-trust config field.
---

Since [API 2.3](../api-changes/v2.3.md) (Companion 5.2), modules can let the user decide which TLS certificates to trust for a connection, with a `tls-trust` [config field](./user-configuration.md). This is for devices which use a certificate that fails normal verification.

## When to use this

Use a `tls-trust` field when your module connects with TLS (such as HTTPS, WSS, or a TLS socket) to a device or server at an address the user enters. For example, the built in web server of a mixer, a media server on the local network, or a self-hosted service.

These often have a certificate which node will reject:

- a self-signed certificate, or one signed by the manufacturer's own CA
- a certificate for a different name or address than the one the user entered, such as one for a hostname while the user entered an IP address
- an expired certificate

Previously, modules would often add a checkbox to turn off certificate verification, or always set `rejectUnauthorized: false`. That accepts every certificate, so the user can't tell if they are talking to the device they expect. With a `tls-trust` field, Companion shows the user the certificate which was rejected, and they can choose to trust it. What is trusted is the public key of that certificate, so a certificate which is reissued with the same key is still accepted. If the device presents a certificate with a different key, which also fails normal verification, the user is asked again.

A certificate which passes normal verification is always accepted, so the field costs nothing for a user who has installed a proper certificate on their device.

**Don't** use it for a fixed public service, such as a cloud API. These have a normal certificate from a public CA, so there is nothing for the user to decide, and offering to trust a different certificate only makes the connection less secure. Keep node's normal verification for these, and don't add the field.

## Adding the field

The field is added to your [`ConfigFields` export](./user-configuration.md#the-configfields-export-api-23). It isn't supported with the older `getConfigFields()` method.

```ts
import type { CompanionStaticConfigFields, CompanionTlsTrustValue } from '@companion-module/base'

export interface MyConfig {
  host: string
  port: number
  tlsTrust: CompanionTlsTrustValue
}

export const ConfigFields: CompanionStaticConfigFields<MyTypes> = [
  { type: 'textinput', id: 'host', label: 'Device address', default: '' },
  { type: 'number', id: 'port', label: 'Port', default: 443, min: 1, max: 65535 },
  { type: 'tls-trust', id: 'tlsTrust', label: 'TLS certificate' },
]
```

If your module has several TLS connections, to different hosts, give each one its own field.

Companion owns the value of this field: your module reads it, but must never write it. It is one of:

- `{ mode: 'verify' }`: only accept certificates which pass normal verification. New connections start with this
- `{ mode: 'pinned', publicKey, fingerprint, ... }`: also accept any certificate with this public key, whatever its hostname, expiry and issuer. This is set when the user trusts a certificate which was reported. The `fingerprint` of the certificate is only shown to the user, it is the `publicKey` which is checked
- `{ mode: 'any' }`: accept any certificate. This is insecure, and is mainly for existing connections which never verified certificates, see [adding the field to an existing module](#adding-the-field-to-an-existing-module)

## Checking certificates with `createTlsVerifier`

The field doesn't do anything until your connections use it. Create a verifier, which checks each connection against the value of the field:

```ts
import { createTlsVerifier } from '@companion-module/base'

const verifier = createTlsVerifier({
  getTrust: () => this.config.tlsTrust,
  report: (certificate) => this.reportUntrustedCertificate('tlsTrust', certificate),
})
```

- `getTrust` is called for each new connection, to get the current value of the field. If it returns `undefined`, as for a config saved before the field existed, only certificates which pass normal verification are accepted.
- `report` is called with each certificate which was not trusted, and with `null` once one was. Pass it on to `reportUntrustedCertificate`, with the `id` of the field.

When a certificate is not trusted, the connection is closed before anything is sent. The certificate is reported to Companion, which shows the connection as in error, and lets the user look at the certificate and trust it. Reporting the same certificate again does nothing, so it is fine for your module to keep retrying the connection.

When the user trusts the certificate, they save the config, and [`configUpdated()`](./overview.md#configupdatedconfig-tconfig-secrets-tsecrets-promisevoid) is called. Connections which are already open aren't checked again, so when the value of the field changes, reconnect.

The verifier can then be used in a few ways, depending on how you connect.

### With `TCPHelper`

Pass it as the `tls` option, and [`TCPHelper`](./connecting.md#tcphelper-class) will connect with TLS:

```ts
const tcp = new TCPHelper(this.config.host, this.config.port, { tls: verifier })
```

The `connect` event, and the `Ok` status, only happen once the certificate is trusted. An untrusted certificate is an error, and the connection is retried as for any other error.

### With `fetch`

`fetch` in node is provided by [undici](https://undici.nodejs.org/). To use the verifier, create an undici `Agent` with a connector from the verifier, and pass it as the `dispatcher`. Import `fetch` from `undici` too, rather than using the global one, so that the `fetch` and `Agent` come from the same version of undici and their types match:

```ts
import { Agent, fetch } from 'undici'

const dispatcher = new Agent({ connect: verifier.undiciConnector() })

const res = await fetch(`https://${host}/api/status`, { dispatcher })
```

You will need to add `undici` as a dependency of your module. Create the `Agent` once, and reuse it for each request. When the value of the field changes, close it and create a new one, so that open connections are not reused.

`undiciConnector()` accepts the options of `tls.connect`, such as `ca`, and a `connectTimeout`, which defaults to 10 seconds.

### With `node:https`, `ws`, axios and others

Many libraries accept an agent for `node:https`. Create one with `httpsAgent()`:

```ts
import WebSocket from 'ws'

const ws = new WebSocket(`wss://${host}`, { agent: verifier.httpsAgent() })
```

This also works for axios (`httpsAgent`) and got (`agent.https`).

### With a TLS socket

For anything else, `verifier.connect()` is a replacement for `tls.connect()` from node:

```ts
const socket = verifier.connect({ host, port })
socket.on('secureConnect', () => {
  // the certificate is trusted
})
```

`secureConnect` is only emitted once the certificate is trusted. The `rejectUnauthorized` and `session` options are ignored.

### Errors

A connection or request with an untrusted certificate fails with a `TlsUntrustedCertificateError`. It has a `certificate` property, describing the certificate which was reported. As the certificate has already been reported to Companion, you don't need to do anything else with it, other than handle the error as you would a failed connection.

## Adding the field to an existing module

For new connections, the field starts as `{ mode: 'verify' }`. For existing connections, add an [upgrade script](./upgrade-scripts.md) with `CreateTlsTrustUpgradeScript`, to set a value which keeps the connection working as it did before:

```ts
import { CreateTlsTrustUpgradeScript } from '@companion-module/base'

export const UpgradeScripts = [
  // ...your existing upgrade scripts
  CreateTlsTrustUpgradeScript({ toField: 'tlsTrust' }),
]
```

Without any other options, this is for a module which never verified certificates, and sets existing connections to `{ mode: 'any' }`.

If your module had a checkbox to turn verification on or off, convert it with `fromField`. The checkbox is removed from the config:

```ts
CreateTlsTrustUpgradeScript({
  toField: 'tlsTrust',
  fromField: 'ignoreCertificates',
  fromFieldMeaning: 'ignore', // a checked box meant certificates were not verified
  fromFieldDefault: false, // the default of the checkbox, for configs saved before it existed
})
```

- `fromFieldMeaning` is `verify` (the default) for a checkbox like `rejectUnauthorized`, or `ignore` for one like `ignoreCertificates`
- `fromFieldDefault` is whether the checkbox counts as checked when it is missing from a config

A checkbox which verified certificates becomes `{ mode: 'verify' }`, and one which didn't becomes `{ mode: 'any' }`. `toField` can be the same as `fromField`, to replace the checkbox with the new field. Connections which already have a value for the field are left alone.

Remember to remove the checkbox from your `ConfigFields`, and stop using it in your code.

:::tip
Connections which are upgraded to `{ mode: 'any' }` still accept any certificate. Consider telling your users in your [help file](../module-setup/file-structure.md) that they can now choose to verify the certificate instead.
:::

## Further reading

- [User-config definitions](./user-configuration.md)
- [Connecting to your device](./connecting.md)
- [Upgrade scripts](./upgrade-scripts.md)
- [Autogenerated docs for `createTlsVerifier`](https://bitfocus.github.io/companion-module-base/functions/createTlsVerifier.html)
