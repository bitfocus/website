---
title: 'manifest.json Config'
sidebar_label: 'manifest.json file'
sidebar_position: 2
description: Specification of the Companion manifest file
---

Starting with Companion 3.0, Companion looks at the `companion/manifest.json` file for module information (before 3.0 it looked at `package.json`) This provides a companion specific and programming language agnostic manifest about your module. In the future this will allow us to do more powerful things!

Read the [auto-generated documentation for manifest.json](https://bitfocus.github.io/companion-module-base/interfaces/ModuleManifest.html) for more details.

Tip: At any point you can validate your `manifest.json` by running `yarn companion-module-check`.

## Format

If you are comfortable reading or working with JSON Schema, you can find the [formal definition in the module-base repo](https://github.com/bitfocus/companion-module-base/blob/main/packages/base/assets/manifest.schema.json)

A full manifest definition is:

```json
{
  "$schema": "../node_modules/@companion-module/base/assets/manifest.schema.json",
  "type": "connection",
  "id": "fake-module",
  "name": "Fake Module Widget",
  "shortname": "fake",
  "description": "Fake Module",
  "manufacturer": "Fake Module",
  "products": ["Fake"],
  "keywords": ["Fake"],
  "version": "0.0.0",
  "license": "MIT",
  "repository": "git+https://github.com/bitfocus/companion-module-fake-module.git",
  "bugs": "https://github.com/bitfocus/companion-module-fake-module/issues",
  "maintainers": [
    {
      "name": "Your name",
      "email": "your.email@example.com"
    }
  ],
  "legacyIds": [],
  "runtime": {
    "type": "node22",
    "api": "nodejs-ipc",
    "apiVersion": "0.0.0",
    "entrypoint": "../dist/index.js"
  }
}
```

## Properties

- `id` unique id of your module. This has to match the repository name excluding the `companion-module-`
- `$schema` (Optional) Path to the JSON schema, so that your editor can offer suggestions and validation.
- `type` The type of module. This must be `connection` for modules using API 2.0 or later.
- `name` The display name shown for your module throughout Companion. See [Display name](#display-name) below for how this is used, and what to set it to.
- `shortname` A short name for your module. This is used as the basis for the default label Companion suggests when a user adds a connection using your module, so keep it concise.
- `description` A short, human-readable description of your module, shown to users in the module list.
- `manufacturer` The name of the manufacturer or brand of the product(s) your module controls. This is also used, together with `products`, to generate a display name when `name` matches `id` (see [Display name](#display-name)).
- `products` An array of strings with the names of the products supported by your module. Often there is only a single product or sometimes the name of a series of products is better known than the products itself, then it is also good to give the series name. Your module will be listed with all associated product names, and users can search by them.
- `keywords` Keywords to allow users to more easily find your module by searching, please do not repeat the manufacturer or product names here.
- `version` Version of your module. This should be left as `0.0.0`, the build process populates with the value in your `package.json`
- `license` License the packaged module is distributed under. Supported values are `MIT` (recommended), `GPL-2.0-only` and `GPL-3.0-only`. This is distinct from the `license` in your `package.json`, which is the license of your own source and must be `MIT`. See [Licensing a Companion Module](../module-lifecycle/licensing.md) for the full rules.
- `repository` Git URL to the repository
- `bugs` URL to the issue tracker. Users can follow this link to report bugs
- `maintainers` List of maintainers of this module.
- `legacyIds` (Optional) List of old module ids. If the module has been renamed, the old names should be listed here to allow for seamless upgrading of old configs
- `runtime` This defines the runtime requirements of your module. Described more below

The runtime block is defined as:

- `type` This can be `node18`, `node22` or `node26`, depending on the required version of Node.js. (`node26` was added in [API 2.1](../api-changes/v2.1.md), and backported to [API 1.15](../api-changes/v1.15.md).) In the future this may allow for other languages to be used.
- `api` This must be `nodejs-ipc`. It defines the protocol used between your module and Companion. In the future more options will be possible, to allow for other languages.
- `apiVersion` This should be left as `0.0.0`, the build process populates with the correct value
- `entrypoint` The main JavaScript file for your module. This is what companion will execute to start your module.

## Display name

The display name is how your module is labelled throughout Companion: in the list when adding a connection, in the connections list, and in the header of the connection edit panel.

Companion chooses it as follows:

- If your module uses API 2.0 or later (`"type": "connection"`) and `name` is **different** from `id`, `name` is used as-is.
- Otherwise, Companion generates a display name from `manufacturer` and `products`, in the form `Manufacturer: Product A; Product B`. If `products` is empty, just the `manufacturer` is used.

The fallback is there for backwards compatibility: for many years `name` was expected to match `id`, so most existing modules still have it set that way. Modules using API 1.x always use the generated name, whatever `name` is set to. Companion versions before 4.3.4 also always use the generated name.

The generated name works well for a module with one or two products, but gets long and repetitive when a module supports many devices. Setting `name` gives you control over this, and we recommend that all modules do so.

When choosing a display name:

- Make it human readable, with normal capitalisation and spacing, e.g. `Blackmagic Design ATEM` rather than `bmd-atem`.
- Include the manufacturer, followed by the product, product family or protocol the module controls.
- Keep it short. There is no need to list every supported model; those belong in `products`, which are still searchable and shown alongside the name.
- Don't include words such as "Companion" or "module".
- Make sure it is not identical to `id`, otherwise it will be ignored.

The `manufacturer` and `products` fields are still used for searching, so keep them accurate even once you have set a display name.

:::note
In a future API version, setting a proper `name` may become required.
:::
