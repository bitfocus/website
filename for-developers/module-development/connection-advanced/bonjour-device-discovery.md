---
title: Bonjour Device Discovery
sidebar_label: Bonjour Device Discovery
sidebar_position: 2
description: How to set up Bonjour Device Discovery in the user configuration.
---

Bonjour is a standardised method of device discovery, utilising MDNS.

Starting with [API 1.7](../api-changes/v1.7.md) (Companion 3.2), Companion allows you to easily discover devices using the Bonjour protocol, thus helping users with configuration.

## Setting up Bonjour

You can do this by defining a config field such as:

```js
{
	type: 'bonjour-device',
	id: 'bonjour_host',
	label: 'Bonjour Test',
	width: 6,
},
```

and in your `companion/manifest.json`:

```js
	"bonjourQueries": {
		"bonjour_host": {
			"type": "blackmagic",
			"protocol": "tcp",
			"txt": {
				"class": "AtemSwitcher"
			}
		}
	}
```

These two structures are linked by the common id, in the future this will allow us to automate device discovery further.

In the UI, this field will look like:  
![image](../images/bonjour.png)

The 'Manual' option is always shown, and must be handled to allow users to manually specify an address for environments where Bonjour does not work.  
This can be achieved with further config fields such as:

```js
{
	type: 'textinput',
	id: 'host',
	label: 'Target IP',
	isVisibleExpression: `!$(options:bonjour_host)`,
	default: '',
},
```

Note the presence of the `isVisibleExpression`, to control the visibility of the fields depending on whether a bonjour discovered device has been selected.

In your module code, the `bonjour_host` will have a value such as `10.0.0.1:8000` or null. Since [API 2.3](../api-changes/v2.3.md), you can instead [get the whole service](#getting-the-whole-service-api-23), including which query it matched and its txt record.

### Writing your Bonjour Query

We currently support a subset of the possible query options. In all queries, the `type` and `protocol` must be set.  
If your device needs further filtering, this can be done by specifying any `txt` field values the entries must have.

Since [API 1.10](../api-changes/v1.10.md) each entry in the manifest under `bonjourQueries` can be an array, to allow you to run multiple queries in parallel. This can be useful when supporting multiple models which use slightly different queries

Since [API 1.12](../api-changes/v1.12.md) it is possible to filter by `port` number in the query. It is recommended to only use this as a last resort, as port numbers are often configurable.

Since [API 2.0](../api-changes/v2.0.md) it is possible to specify an `addressFamily` for the query. This allows you to specify whether `ipv4`, `ipv6` or both (`ipv4+6`) addresses are returned by the query.

## Getting the whole service (API 2.3+)

Since [API 2.3](../api-changes/v2.3.md) (Companion 5.2), a `bonjour-device` field can set `valueFormat: 'service'`. Its value is then an object describing the service which the user selected, rather than a `host:port` string:

```js
{
	type: 'bonjour-device',
	id: 'bonjour_host',
	label: 'Device',
	valueFormat: 'service',
},
```

The value is a [`CompanionBonjourService`](https://bitfocus.github.io/companion-module-base/types/CompanionBonjourService.html), or `null` for 'Manual':

```ts
{
  name: 'Studio ATEM', // the instance name
  fqdn: 'Studio ATEM._blackmagic._tcp.local',
  hostname: 'atem-1234.local', // for display only
  type: 'blackmagic', // the type of the query it matched
  protocol: 'tcp', // the protocol of the query it matched
  host: '10.0.0.1', // the address to connect to
  port: 9910,
  txt: { class: 'AtemSwitcher' }, // a key without a value is ''
}
```

This is useful when you have several queries, such as for a protocol over both tcp and udp, as `type` and `protocol` tell you which one matched. The `txt` record can also tell you about the device, such as its model.

Read the value with `parseBonjourDeviceValue()`, which checks its shape and gives `null` for anything which can't be used:

```ts
import { parseBonjourDeviceValue } from '@companion-module/base'

const device = parseBonjourDeviceValue(config.bonjour_host, { type: 'blackmagic', protocol: 'tcp' })
if (device) {
  connect(device.host, device.port)
} else {
  connect(config.host, config.port) // 'Manual' was selected
}
```

The second argument fills in the `type` and `protocol` for a `host:port` string, which is what the field saved before you switched to `valueFormat: 'service'`. This means you can also use it in an [upgrade script](../connection-basics/upgrade-scripts.md), to convert the values saved by existing connections:

```ts
function convert_bonjour_device(context, props) {
  const config = props.config
  if (typeof config?.bonjour_host === 'string') {
    config.bonjour_host = parseBonjourDeviceValue(config.bonjour_host, { type: 'blackmagic', protocol: 'tcp' })
    return { updatedConfig: config, updatedSecrets: null, updatedActions: [], updatedFeedbacks: [] }
  }
  return { updatedConfig: null, updatedSecrets: null, updatedActions: [], updatedFeedbacks: [] }
}
```

:::warning
The value is a snapshot of the service from when the user selected it. Companion does not update it if the device changes, so don't read live state from it.

Connect using `host` and `port`. Don't resolve the `fqdn` or `hostname` yourself: mDNS doesn't work on every network, so a lookup when connecting will often fail where the saved address works.
:::

### Identity and labels

With `valueFormat: 'service'`, two more properties control how the services are shown. Both are [expressions](/user-guide/beta/expressions/), which can use `$(service:name)`, `$(service:fqdn)`, `$(service:hostname)`, `$(service:type)`, `$(service:protocol)` and `$(service:txt)`.

- `identityExpression` decides which services are the same device. Services with the same identity are shown as one choice, and the selected value is matched to the discovered services by it. The default is `$(service:fqdn)`, which makes each service its own choice. Use `$(service:name)` to show a device which announces several types only once. This must not use the host or port, as they can change. When several services have the same identity, the one from the first query in the manifest is used.
- `labelExpression` decides how each choice is shown. It can also use `$(service:host)` and `$(service:port)`. The default is `` `${$(service:name)} (${$(service:host)}:${$(service:port)})` ``.

```js
{
	type: 'bonjour-device',
	id: 'bonjour_host',
	label: 'Device',
	valueFormat: 'service',
	identityExpression: '$(service:name)',
	labelExpression: '`${$(service:name)} (${$(service:txt).model})`',
},
```

## Further Reading

- [User Config](../connection-basics/user-configuration.md)
- [Autogenerated docs for the module `InstanceBase` class](https://bitfocus.github.io/companion-module-base/classes/InstanceBase.html)
