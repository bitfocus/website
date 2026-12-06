---
title: Surface Models and Appearance
sidebar_label: Models & Appearance
sidebar_position: 15
description: Declaring the models your plugin supports, and describing what each surface physically looks like.
---

The [layout](./layout.md) tells Companion which controls a surface has and what to draw on them.
Two further, related pieces of information let Companion show users a faithful picture of the
hardware:

- **Models**: every kind of device your plugin can drive, declared up front, so a user can see and
  set up a surface without having it in front of them.
- **Appearance**: what the face of a device physically looks like (its proportions, colour,
  artwork, and where each control really sits) so Companion can draw it with the controls overlaid.

Both require `@companion-surface/base` v1.5 (Companion 5.2+); see the
[changelog](../api-changes/v1.5.md).

:::tip
These are required fields, but you can opt out by returning `[]` from `getSurfaceModels()` and
setting `surfaceAppearance` and `modelId` to `null`. Please support them if you can: they make a
noticeable difference to users.
:::

## Declaring models {#models}

Implement `getSurfaceModels()` on your [plugin](./overview.md) and return every model it knows how
to drive, whether or not one is connected:

```typescript
import type { SurfaceModelDefinition, SurfacePlugin } from '@companion-surface/base'

export const plugin: SurfacePlugin<MyDeviceInfo> = {
  // ...
  async getSurfaceModels(context): Promise<SurfaceModelDefinition[]> {
    return [
      {
        id: 'mk2-15',
        name: 'Example Panel 15',
        layout: buildLayout(15, context.capabilities),
        appearance: panel15Appearance, // optional, see below
      },
      {
        id: 'mk2-32',
        name: 'Example Panel 32',
        layout: buildLayout(32, context.capabilities),
      },
    ]
  },
}
```

- **`id`**: a stable identifier, unique within your plugin. Only letters, digits, `-`, `_` and `.`
  are allowed, up to 200 characters. Companion stores this id, so if you change it later, anything
  a user has set up against the model is unlinked.
- **`name`**: the name users see, such as `Stream Deck XL`.
- **`layout`**: the controls the model has, in the same [layout](./layout.md) format that a
  connected surface reports.
- **`appearance`**: optional, describes how to draw the model's face. See
  [Appearance](#appearance). A model without one is still worth declaring, as Companion can draw it
  from its layout.

Companion calls `getSurfaceModels()` once, straight after `init()` completes. The `context`
contains the same `HostCapabilities` a surface is given, so you can build each model's layout under
the same constraints as a live surface, for example including `leds` only when `supportsLeds` is
set. If the models can't be known ahead of time, such as for a generic protocol, return an empty
array.

:::tip
Build model layouts and live surface layouts from the same code (like `buildLayout` above) so the
two can't drift apart.
:::

### Validation

Each model is validated on its own. A model that fails validation, or whose id duplicates an
earlier one, is dropped with a warning, and the rest are kept. If `getSurfaceModels()` throws, the
plugin still loads, just without any models. `validateSurfaceModelDefinition` is exported from
`@companion-surface/base` if you want to run the same checks in a unit test:

```typescript
import { validateSurfaceModelDefinition } from '@companion-surface/base'

for (const model of await plugin.getSurfaceModels({ capabilities })) {
  validateSurfaceModelDefinition(model) // throws with a message naming the problem
}
```

### Identifying a connected surface's model {#model-id}

When you [open](./the-surface-instance.md) a surface, set `modelId` in `registerProps` to the id of
the declared model it is. This is how Companion links a connected surface to the right model,
without having to match on names. Set it to `null` if the surface doesn't match any of your
declared models:

```typescript
async openSurface(surfaceId, pluginInfo, context) {
  return {
    surface: new MySurface(surfaceId, pluginInfo, context),
    registerProps: {
      // ...
      surfaceLayout: buildLayout(pluginInfo.keyCount, context.capabilities),
      surfaceAppearance: appearanceFor(pluginInfo.model),
      modelId: pluginInfo.model, // eg 'mk2-15'
    },
  }
}
```

If `modelId` names a model your plugin didn't declare, it is cleared with a warning.

:::note
A model's `layout` and `appearance` are only used while no surface of that model is connected. A
connected surface is always drawn from the `surfaceLayout` and `surfaceAppearance` it reports when
it opens, which can legitimately differ from the model's.
:::

## Appearance {#appearance}

A layout places controls on a grid. An **appearance** describes the device's actual face. You can
include one on a model definition, and in `registerProps` as `surfaceAppearance`. Set
`surfaceAppearance` to `null` if you don't have one, and Companion falls back to geometry derived
from the layout.

```typescript
import type { SurfaceAppearanceDefinition } from '@companion-surface/base'

const panel15Appearance: SurfaceAppearanceDefinition = {
  size: { width: 120, height: 80 },
  bodyColor: '#1a1a1a',
  bodyImage: 'data:image/svg+xml;base64,...', // optional
  controls: {
    '0/0': { x: 10, y: 10, width: 18, height: 18, shape: { shape: 'rect', cornerRadius: 2 } },
    '0/1': { x: 32, y: 10, width: 18, height: 18, shape: { shape: 'rect', cornerRadius: 2 } },
    '0/2': { x: 56, y: 10, width: 16, height: 16, kind: 'encoder', label: 'VOL' },
    // ...one entry for every control in the layout
  },
}
```

### The face

- **`size`**: the extent of the whole face. All other measurements are in these units, with the
  origin at the top left and y increasing downwards. Only the ratios matter, so use whatever unit
  is convenient, such as millimetres from a datasheet.
- **`bodyColor`**: the colour of the device itself as `#rrggbb`, meaning the colour of the
  plastic, not a colour picked to suit a theme. With no `bodyImage` it fills the face.
- **`bodyImage`**: optional artwork, drawn over `bodyColor` and under the controls. It must be an
  inline base64 `data:` URI of an SVG, PNG or WebP image, up to 512KiB in total. SVG is preferred.
  An SVG must use a `viewBox` of `0 0 <width> <height>` matching `size`, so the artwork and control
  positions share one coordinate system. A raster image is stretched to fill `size`.

:::tip
Keep the artwork simple: an outline, recesses and printed markings, not a photograph. The controls
are drawn on top of it, so don't include the buttons themselves.
:::

### Controls

`controls` says where each control sits, keyed by the same control ids as the layout:

- **`x`, `y`, `width`, `height`**: the control's bounds, in face units. Controls may overhang the
  face or overlap each other. Later entries are drawn, and hit-tested, on top of earlier ones.
- **`kind`**: one of `button` (the default), `encoder`, `jog`, `shuttle` or `lcd-segment`, so the
  control can be drawn appropriately, such as a knob instead of a round button.
- **`shape`**: `{ shape: 'rect', cornerRadius? }` or `{ shape: 'ellipse' }`. Defaults to an
  ellipse for `jog` and `shuttle`, and a square-cornered rectangle otherwise. An `encoder` is
  always drawn as an ellipse. For a fully rounded touch-strip segment, use a `cornerRadius` of half
  the shorter side.
- **`label`**: optional legend printed on the hardware, such as `CUT`, up to 64 characters. It is
  drawn on the face where there is no artwork.

The appearance must include **every** control in the layout, otherwise the whole appearance is
ignored, as mixing declared geometry with derived geometry would produce a device with holes in it.
Ids that the layout doesn't have are ignored.

### Validation

Appearances are validated more leniently than layouts. If the one reported by an opened surface is
malformed or misses a control, it is discarded with a warning and the surface still opens normally.
On a model definition, an invalid appearance causes that model to be dropped.

To check an appearance yourself, `@companion-surface/base` exports `validateSurfaceAppearance`,
which throws on a malformed appearance, and `appearanceCoversLayout`, which returns the layout
control ids the appearance is missing:

```typescript
import { appearanceCoversLayout, validateSurfaceAppearance } from '@companion-surface/base'

validateSurfaceAppearance(panel15Appearance)
expect(appearanceCoversLayout(panel15Layout, panel15Appearance)).toEqual([])
```

The full schema is in the
[generated reference](https://bitfocus.github.io/companion-surface-api/). The
[Elgato Stream Deck module](https://github.com/bitfocus/companion-surface-elgato-stream-deck)
declares its models and their appearances, and is a good complete example.
