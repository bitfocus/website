---
title: Module User-Config Definitions
sidebar_label: User-Config Definitions
sidebar_position: 15
description: Module user configuration and secrets details.
---

The module configuration is like preferences for the connection. E.g. the IP-address of the device controlled by the instance. The config object itself is a JavaScript object defined by you. In TypeScript, you create a type or interface to define your config object and then use that type in declaring your InstanceBase class, i.e. `class ModuleInstance extends InstanceBase<MyTypes>` (see src/main.ts in the [TypeScript module template](https://github.com/bitfocus/companion-module-template-ts)).

Secrets is a new feature (since [API 1.13 - Companion 4.1](../api-changes/v1.13#secrets)). By defining a field as a secret, Companion will store its values in a separate secrets object. This allows Companion to be more careful in avoiding logging of this object, and allows the user to easily omit these values when exporting their configuration, which is beneficial for sharing with others.

The fields available for secrets is quite limited, as we expect it to only be useful for API keys, usernames, passwords and similar things. If other field types would be useful, let us know and we can look at adding more.

## Defining the config fields

The fields you can use here are similar to the ones for actions and feedbacks, but with some differences. See the [list of field types](./input-field-types.md) for more details. The linked documentation states any limitations that apply when used for the configuration, or if they are not allowed.

Fields of the type `secret-text` are stored in the secrets object, the rest go into the config object.

### The `ConfigFields` export (API 2.3+)

Since [API 2.3](../api-changes/v2.3.md) (Companion 5.2), the config fields are exported from your main file as `ConfigFields`, alongside your module class and [upgrade scripts](./upgrade-scripts.md):

```ts
import type { CompanionStaticConfigFields } from '@companion-module/base'

export const ConfigFields: CompanionStaticConfigFields<MyTypes> = [
  {
    type: 'textinput',
    id: 'host',
    label: 'Device address',
    default: '',
  },
  {
    type: 'number',
    id: 'port',
    label: 'Port',
    default: 9000,
    min: 1,
    max: 65535,
  },
  {
    type: 'secret-text',
    id: 'password',
    label: 'Password',
    default: '',
  },
]
```

Or for CommonJS, `module.exports.ConfigFields = [...]`.

The fields are typed against your [module types](./overview.md#typescript-generics): the `id` of a `secret-text` field must be a key of your `secrets`, and the `id` of every other field which has a value must be a key of your `config`. `static-text` and `button` fields have no value, so their `id` doesn't need to be in your config.

As this is a constant, the fields are the same for every connection of your module, and can't be built from the config or from the state of the device. If you need to show choices which come from the device or the network, such as a list of discovered devices, use a [dynamic dropdown](../connection-advanced/config-panel.md#dynamic-dropdowns) instead.

Exporting `ConfigFields` is also what allows the newer config features to be used:

- the [`tls-trust` field](#tls-certificates), for devices with a self-signed certificate
- the [config panel](../connection-advanced/config-panel.md), for dynamic dropdowns, updating text and buttons while the user has the config open

:::tip
If your module exports `ConfigFields` and also has a `getConfigFields()` method, the method is ignored, and a warning is logged.
:::

### The `getConfigFields()` method (before API 2.3)

Before API 2.3, the config fields are returned from the [`getConfigFields()` method](https://bitfocus.github.io/companion-module-base/classes/InstanceBase.html#getconfigfields) of your module class:

```ts
getConfigFields(): SomeCompanionConfigField[] {
  return [
    {
      type: 'textinput',
      id: 'host',
      label: 'Device address',
      width: 8,
      default: '',
    },
  ]
}
```

Companion calls this when the configuration panel is opened for your module, so that it can present the correct fields to the user.

This method continues to work, so there is no rush to change. It is deprecated since API 2.3 though, and we recommend switching to the `ConfigFields` export when you next work on your module, which also lets you use the newer config features. To switch, move the array it returns into the `ConfigFields` export, and remove the method. If your module was returning different fields depending on the config or the state of the device, look at [dynamic dropdowns](../connection-advanced/config-panel.md#dynamic-dropdowns) or [`isVisibleExpression`](./input-field-types.md#controlling-field-visibility) instead.

:::note
Since API 2.3, `getConfigFields()` is optional in the TypeScript types. If your module calls `this.getConfigFields()` itself, it will now get a 'possibly undefined' error. That call never had any effect on Companion, so can be removed.
:::

## Config values: `init()`, `configUpdated()` and `saveConfig()`

When your module is initialised, you will be provided a copy of the config in the [`init()`](https://bitfocus.github.io/companion-module-base/classes/InstanceBase.html#init) method, and any time the user changes the configuration, [`configUpdated()`](https://bitfocus.github.io/companion-module-base/classes/InstanceBase.html#configupdated) will be called.

If you need to programmatically change the config object, for example to save some persistent state or to allow actions to change the config, call `saveConfig(newconfig)`. (This will not trigger `configUpdated()`.)

:::tip

The `saveConfig()`, `configUpdated()` and `init()` methods also provide or accept a secrets object when you are defining any secret fields.

:::

The contents of the config and secrets objects must be JSON safe values, due to how they are stored. Make sure to not try and use a non-json safe object or it either won't be saved, or will throw an error that can crash your module.

Not every property of your config or secrets object needs to have a field. For example, if you want to store some internal state that persists between sessions, it can be added to the config object and saved with a call to `saveConfig`.

## TLS certificates

Since [API 2.3](../api-changes/v2.3.md) (Companion 5.2), if your module connects with TLS (HTTPS, WSS or a TLS socket) to a device or server at an address the user enters, you should add a `tls-trust` field. Many devices use a self-signed certificate, or one issued for a different address, which fail normal verification. With this field the user can see that certificate and choose to trust it, instead of your module offering a checkbox to turn off verification.

This doesn't apply to a fixed public service, such as a cloud API, which has a normal certificate. Keep the normal verification for those, and don't add this field.

```ts
export const ConfigFields: CompanionStaticConfigFields<MyTypes> = [
  // ...
  {
    type: 'tls-trust',
    id: 'tlsTrust',
    label: 'TLS certificate',
  },
]
```

The field only does something once your connection uses it, through `createTlsVerifier`. See [TLS certificates](./tls-certificates.md) for how to set this up, and how to add the field to an existing module.

The `tls-trust` field requires the [`ConfigFields` export](#the-configfields-export-api-23).

## Layout (deprecated)

:::tip

Since API v1.14, we are working to unify the layout of this configuration to match elsewhere in Companion, meaning this value is not respected by default.

At the moment it is possible to opt into the old layout, if you are not ready to ensure this works well for your module, you can opt out by adding in the constructor `this.options.disableNewConfigLayout = true`. This should only be done as a temporary measure, at some point in the future this will not be supported.

If you do this, let us know what is missing for you to switch. We recognise that there may be functionality you need and want to expand upon what the new layout offers. Reach out on [GitHub](https://github.com/bitfocus/companion/issues) to let us know what you need to be able to migrate.

:::

The `width` property of each field is only used by the old layout. It is a value 1-12, specifying how many columns the field needs in the UI.

Since [API 2.3](../api-changes/v2.3.md), `width` is optional, so you only need to set it if you have opted into the old layout. Before API 2.3 it is required on every field.

## Device discovery

If you are connecting over the network, your device may be discoverable using the Bonjour protocol. See the advanced topic [Bonjour Device Discovery](../connection-advanced/bonjour-device-discovery.md) for further details.

If your device uses a different discovery mechanism, you can run it yourself while the config is open, and show what it finds in a [dynamic dropdown](../connection-advanced/config-panel.md#dynamic-dropdowns) (API 2.3+). We would still like to hear about it, so that we can expand the built in support for more devices. Reach out on [GitHub](https://github.com/bitfocus/companion/issues)

## Further reading

- [Autogenerated docs for the module `InstanceBase` class](https://bitfocus.github.io/companion-module-base/classes/InstanceBase.html)
- [Input-field Types (Options)](./input-field-types.md)
- [TLS certificates](./tls-certificates.md)
- [The config panel](../connection-advanced/config-panel.md)
- [Bonjour Device Discovery](../connection-advanced/bonjour-device-discovery.md)
- [Upgrade scripts](./upgrade-scripts.md)
