---
title: The Config Panel
sidebar_label: Config Panel
sidebar_position: 1
description: Updating the config fields while the user has the config panel open, with dynamic dropdowns, text and buttons.
---

Since [API 2.3](../api-changes/v2.3.md) (Companion 5.2), your module can be told when the user opens the config panel for a connection, and can update some of the [config fields](../connection-basics/user-configuration.md) while it is open. This allows you to:

- run a discovery of devices, or fetch a list from the device, and show the results as the choices of a [dropdown](#dynamic-dropdowns)
- show the [progress or results](#updating-text) of that as text
- add [buttons](#buttons) which run something in your module, such as rescanning the network

This needs your config fields to be defined with the [`ConfigFields` export](../connection-basics/user-configuration.md#the-configfields-export-api-23). None of this is available to modules using the older `getConfigFields()` method.

:::tip
Before API 2.3, some modules returned different fields from `getConfigFields()` when it was called, or used it as a signal that the panel had been opened. That is replaced by this, as the `ConfigFields` are constant.
:::

## `handleConfigPanel()`

Implement the `handleConfigPanel()` method in your module class. Companion calls this when a config panel for this connection is opened while none were already open. The session lasts until the last panel for the connection is closed, or the connection is stopped, at which point `ctx.signal` is aborted.

```ts
handleConfigPanel(ctx: CompanionConfigPanelContext<MyTypes>): void {
  const scanner = startDiscovery()

  scanner.on('update', (devices) => {
    ctx.updateChoices(
      'device',
      devices.map((d) => ({ id: d.address, label: d.name })),
    )
  })

  ctx.signal.addEventListener('abort', () => {
    scanner.stop()
  })
}
```

There is only one session at a time for each connection, no matter how many panels the user has open.

The `ctx` object has:

- `signal`, an [`AbortSignal`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) which is aborted when the session ends. Calls to `ctx` after this are ignored, and you should stop any work you started for the session.
- `updateChoices(fieldId, choices)`, to set the choices of a [dynamic dropdown](#dynamic-dropdowns).
- `updateText(fieldId, text)`, to [change the text](#updating-text) of a `static-text` field.
- `onButtonPress(fieldId, handler)`, to handle presses of a [button](#buttons).

The updates are sent to Companion in small batches, so it is fine to call these often.

:::note
`handleConfigPanel()` is not called for a module which still uses `getConfigFields()`, and a warning is logged.
:::

## Dynamic dropdowns

A `dropdown` or `multidropdown` config field can set `dynamicChoices: true`. Its `choices` are then provided by calling `ctx.updateChoices()`, rather than by the field definition:

```ts
export const ConfigFields: CompanionStaticConfigFields<MyTypes> = [
  {
    type: 'dropdown',
    id: 'device',
    label: 'Device',
    choices: [],
    default: '',
    dynamicChoices: true,
  },
]
```

Until your module calls `updateChoices()` for the field, it is shown as still searching. If a search finds nothing, call it with an empty array, so that the user can see that.

As the choices only exist while the panel is open, the saved value of the field is validated as if `allowCustom` were set. Your module must be prepared to handle a value which is no longer one of the choices, such as a device which isn't on the network at the moment.

If your module doesn't implement `handleConfigPanel()`, `dynamicChoices` is ignored, and a warning is logged.

## Updating text

`ctx.updateText()` replaces the text of a `static-text` field. You can use this to show the status of a search, or information read from the device:

```ts
ctx.updateText('scan_status', 'Searching for devices…')
```

A `static-text` field with no label and an empty value is not shown, so you can use this to show or hide a hint. The field is defined as normal in your `ConfigFields`, with the value to show before your module updates it:

```ts
{
  type: 'static-text',
  id: 'scan_status',
  label: '',
  value: '',
},
```

## Buttons

A `button` config field shows a button in the config panel, which runs a handler in your module when pressed. It has no value, so is not stored in the config.

```ts
export const ConfigFields: CompanionStaticConfigFields<MyTypes> = [
  { type: 'button', id: 'rescan', label: 'Rescan network' },
  { type: 'button', id: 'refresh', label: 'Read settings from device', disabledWhileDirty: true },
]
```

Register a handler for it from `handleConfigPanel()`, with `ctx.onButtonPress()`:

```ts
handleConfigPanel(ctx: CompanionConfigPanelContext<MyTypes>): void {
  ctx.onButtonPress('rescan', async ({ signal }) => {
    ctx.updateText('scan_status', 'Scanning…')
    await scanner.restart(signal)
    ctx.updateText('scan_status', '')
  })
}
```

- The button is disabled while it has no handler, and while a press is running.
- If the handler throws or rejects, the error is shown to the user in the config panel.
- The `signal` given to the handler is aborted when the session ends. A handler which takes a while should stop when it is.
- Registering a handler for the same button again replaces the previous one. `onButtonPress()` returns a function which removes the handler, so you can disable the button again.
- Set `disabledWhileDirty: true` to disable the button while the user has unsaved changes in the panel. Use this when the press acts on the saved config, such as connecting to the saved address.

Buttons need `handleConfigPanel()`. If your module doesn't implement it, the buttons are removed, and a warning is logged.

:::tip
Before API 2.3, some modules used a checkbox as a one-shot button, by watching for it to be checked in `configUpdated()`. A `button` field is a better fit for this, as it doesn't need the user to save the config.
:::

## Further reading

- [User-config definitions](../connection-basics/user-configuration.md)
- [Input field types](../connection-basics/input-field-types.md)
- [Bonjour Device Discovery](./bonjour-device-discovery.md)
- [Autogenerated docs for `CompanionConfigPanelContext`](https://bitfocus.github.io/companion-module-base/interfaces/CompanionConfigPanelContext.html)
