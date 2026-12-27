---
title: Module Input Field Types
sidebar_label: Input Fields (Options)
sidebar_position: 18
description: Module input field types and definition details.
---

Companion has a standardised set of input fields usable across [action](./actions.md), [feedback](./feedbacks.md), or [user-config](./user-configuration.md) definitions.  
There are some small differences in what is available where, documented here.

## Option types

When defining actions, feedbacks and module config definitions, the object includes a property called `options:` that takes a list of input-field definitions. For example,

```javascript
{
    action1: {
        name: 'My First Action',
        description: 'a bit more detail',
        options: [
            {
                type: 'number',
                label: 'Source',
                id: 'source',
                default: 1,
            },
            {
                type: 'dropdown',
                id: 'camera',
                label: 'Select Camera',
                choices: [
                    { id: 'a', label: 'Camera A' },
                    { id: 'b', label: 'Camera B' },
                ],
                default: 'a',
            },
        ],
        callback: (event) => {
            // report the user-selected options:
            console.log(JSON.stringify(event.options))
        }
    }
}
```

All the types are described in the auto-generated [api documentation](https://bitfocus.github.io/companion-module-base/), linked below. Unfortunately it is only possible to view the documentation for the latest version of `@companion-module/base`, but we do our best to clarify when things were added inside the documentation.

There are some [common properties](https://bitfocus.github.io/companion-module-base/types/CompanionInputFieldBase.html) across every type of input. Each type can also take additional properties as documented:

- [Static Text](https://bitfocus.github.io/companion-module-base/types/CompanionInputFieldStaticText.html) `type: 'static-text'`
- [Text](https://bitfocus.github.io/companion-module-base/types/CompanionInputFieldTextInput.html) `type: 'textinput'`
- [Color Picker](https://bitfocus.github.io/companion-module-base/types/CompanionInputFieldColor.html) `type: 'colorpicker'`
- [Dropdown](https://bitfocus.github.io/companion-module-base/types/CompanionInputFieldDropdown.html) `type: 'dropdown'`
- [Multi Dropdown](https://bitfocus.github.io/companion-module-base/types/CompanionInputFieldMultiDropdown.html) `type: 'multidropdown'`
- [Checkbox](https://bitfocus.github.io/companion-module-base/types/CompanionInputFieldCheckbox.html) `type: 'checkbox'`
- [Number](https://bitfocus.github.io/companion-module-base/types/CompanionInputFieldNumber.html) `type: 'number'`

Actions also accept:

- [Custom Variable](https://bitfocus.github.io/companion-module-base/types/CompanionInputFieldCustomVariable.html) `type: 'custom-variable'`

User-Config options also accept:

- [Bonjour Device](https://bitfocus.github.io/companion-module-base/types/CompanionConfigFieldBonjourDevice.html) `type: 'bonjour-device'`, see [Bonjour Device Discovery](../connection-advanced/bonjour-device-discovery.md)
- [Secret Text](https://bitfocus.github.io/companion-module-base/types/CompanionConfigFieldSecret.html) `type: 'secret-text'`
- [TLS Trust](https://bitfocus.github.io/companion-module-base/types/CompanionConfigFieldTlsTrust.html) `type: 'tls-trust'` (API 2.3+), see [TLS certificates](./tls-certificates.md)
- [Button](https://bitfocus.github.io/companion-module-base/types/CompanionConfigFieldButton.html) `type: 'button'` (API 2.3+), see [the config panel](../connection-advanced/config-panel.md#buttons)

The `tls-trust` and `button` fields need the config fields to be defined with the [`ConfigFields` export](./user-configuration.md#the-configfields-export-api-23).

Since [API 2.3](../api-changes/v2.3.md), the user-config fields have their own types, such as [`CompanionConfigFieldDropdown`](https://bitfocus.github.io/companion-module-base/types/CompanionConfigFieldDropdown.html), which describe exactly what is accepted there. Config `dropdown` and `multidropdown` fields can also set `dynamicChoices`, to have their choices [provided while the config panel is open](../connection-advanced/config-panel.md#dynamic-dropdowns).

Since [API 2.3](../api-changes/v2.3.md), [preset local variables](./presets.md#preset-variables) can also define an input field, from `textinput`, `dropdown`, `multidropdown`, `number`, `checkbox` and `colorpicker`. These have no `id` or `default`.

## Validating text inputs

A `textinput` field can have a `regex`, which is used to show the user whether the value they have entered is valid. Some common patterns are provided by the `Regex` export:

```js
import { Regex } from '@companion-module/base'

{
    type: 'textinput',
    id: 'mac',
    label: 'MAC Address',
    default: '',
    regex: Regex.MAC_ADDRESS,
}
```

This only informs the user, so your module must still handle invalid values.

Before reaching for a regex, check whether another field type fits better. For numbers use a `number` field, for true/false use a `checkbox`, and to require a value use `minLength: 1`. For a device address, it is best to allow any text, so that the user can enter a hostname or an IPv6 address. Only use `Regex.IPV4` or `Regex.IPV6` if the device requires that kind of address.

Since [API 2.2](../api-changes/v2.2.md), `Regex.IP`, `HOSTNAME`, `PORT`, `PERCENT`, `BOOLEAN`, `SOMETHING`, and the `NUMBER` and `FLOAT` variants are deprecated, and log a warning when used. `Regex.MAC_ADDRESS` and `Regex.TIMECODE` are still fine to use.

## Controlling field visibility

You can conditionally show or hide an input field based on the values of other fields in the same definition.

### `isVisibleExpression` (API 1.12+)

The `isVisibleExpression` property takes a string written in Companion's expression syntax. The field is shown only when the expression evaluates to a truthy value.

```js
{
    type: 'number',
    id: 'speed',
    label: 'Speed',
    isVisibleExpression: '$(options:mode) == "manual"',
}
```

The expression syntax reuses Companion's expression language, but is **intentionally limited to the `$(options:fieldId)` namespace** — referencing real Companion variables is not supported.

#### In actions and feedbacks

In actions and feedbacks, you can only reference fields that have `disableAutoExpression: true` set. Fields that support being toggled into expression mode by the user can have dynamically changing values, so referencing them could cause fields to be incorrectly hidden and prevent users from editing required inputs.

:::tip

This limitation only applies since API 2.0, before this fields could not become expressions making this not be relevant

:::

#### In user-config

There is no such restriction in user-config (module config) definitions. Since config fields do not support expressions, any config field can be freely referenced in an `isVisibleExpression`.

### `isVisible` (deprecated, removed in API 2.0)

Before API 1.12, conditional field visibility was achieved with a function-based `isVisible` property:

```js
{
    type: 'number',
    id: 'speed',
    label: 'Speed',
    isVisible: (opts) => opts.mode === 'manual',
}
```

:::warning
`isVisible` functions were deprecated in API 1.12 and **are no longer supported as of API 2.0**. Any `isVisible` function will be silently ignored. You must migrate to `isVisibleExpression`.
:::

#### Migration examples

```js
// Before
"isVisible": (opts) => !!opts.otherField
// After
"isVisibleExpression": `!!$(options:otherField)`
```

```js
// Before
"isVisible": (opts) => opts.otherField == 1
// After
"isVisibleExpression": `$(options:otherField) == 1`
```

## Further Readings

It is possible that there are some new field types not linked to in the list above. For the full list for each use, here's a starting point for [action input fields](https://bitfocus.github.io/companion-module-base/types/SomeCompanionActionInputField.html), for [feedback input fields](https://bitfocus.github.io/companion-module-base/types/SomeCompanionFeedbackInputField.html) and for [user-config input fields](https://bitfocus.github.io/companion-module-base/types/SomeCompanionConfigField.html)

### Topics mentioned here:

- [Actions](./actions.md)
- [Feedbacks](./feedbacks.md)
- [User-config](./user-configuration.md)
- [TLS certificates](./tls-certificates.md)
- [The config panel](../connection-advanced/config-panel.md)
- [Bonjour Device Discovery](../connection-advanced/bonjour-device-discovery.md)
- [Custom Variables](../connection-advanced/setting-custom-variables.md)
