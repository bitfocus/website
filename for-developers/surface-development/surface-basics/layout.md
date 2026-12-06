---
title: Declaring the Surface Layout
sidebar_label: Layout
sidebar_position: 14
description: Describing a surface's controls and what should be drawn to them.
---

Each device you [open](./the-surface-instance.md) declares a **layout** (the `surfaceLayout` field
of `registerProps`). The layout tells Companion two things: the **controls** the device has and
where they sit on a grid, and the **style** each control needs drawn — a bitmap of a given size, a
background colour, and/or text.

A layout has two parts: a set of named **style presets** (one called `default` is required), and a
map of **controls**:

```typescript
const myLayout = {
  stylePresets: {
    // Required. Used for any control that doesn't name its own preset.
    default: {
      bitmap: { w: 72, h: 72, format: 'rgb' },
    },
    // Optional extra presets, referenced by name from a control below.
    encoder: {
      text: true,
      colors: 'hex',
    },
  },
  controls: {
    // Ids are typically "row/column". Companion maps these onto its button grid.
    '0/0': { row: 0, column: 0 },
    '0/1': { row: 0, column: 1 },
    '0/2': { row: 0, column: 2, stylePreset: 'encoder' },
  },
}
```

## Style presets

A preset describes what Companion should produce for a control:

- **`bitmap: { w, h, format }`** — request a rendered image of this pixel size. `format` is one of
  `rgb`, `rgba`, `bgr`, `bgra` (default `rgb`). This is what most button surfaces use.
- **`colors: 'hex' | 'rgb'`** — request a background colour instead of (or alongside) a bitmap,
  for buttons with a plain RGB backlight.
- **`leds: { segments, mode }`** — request colours for an addressable strip or ring of LEDs
  attached to the control, such as the ring around a Stream Deck Studio encoder. A gauge on the
  button drives these. `segments` is how many individually addressable LEDs there are, and `mode`
  is how Companion maps the gauge onto them:
  - `'full-ring'` — the LEDs form a complete circle, so the gauge is rendered faithfully (its
    angles, deadzone and colours are respected 1:1). Segment 0 is at 6 o'clock and indices increase
    clockwise.
  - `'simple'` — any other shape, such as a straight strip. The value is swept across all the
    segments, with segment 0 as the 0% end.

  Both describe a logical ordering; if your hardware is wired differently, re-map the segments
  locally. Check `supportsLeds` on the host capabilities first — when the host doesn't support
  LEDs, omit `leds` from your presets and fall back to whatever you'd otherwise draw (e.g. a plain
  backlight colour). Requires `@companion-surface/base` v1.4; see the
  [changelog](../api-changes/v1.4.md#leds).

- **`text` / `textStyle`** — request button text (and text styling) for text-only displays.

Whatever you request here is what arrives in `draw()` — see [Rendering](./rendering.md). Get the
bitmap dimensions right: the resolution you declare is the resolution of the images you'll be
given.

## Controls

Each control has a `row` and `column` (zero-based) and an optional `stylePreset` naming one of your
presets. The control id (the map key) should be unique and is typically `row/column`; it is the
`controlId` you'll see in [draw](./rendering.md) and [input](./input.md) calls.

`row`, `column` and the bitmap `w`/`h` must all be integers — if you compute them, make sure they're
rounded. As of `@companion-surface/base` v1.4 the layout is
[validated against the schema](../api-changes/v1.4.md#layout-validation) when the surface is opened,
so a malformed layout fails there with an error naming the problem. `validateSurfaceLayout` is
exported if you want to run the same check in a unit test.

The full schema (including pixel formats and style options) is in the
[generated reference](https://bitfocus.github.io/companion-surface-api/). For a device that
describes several different models, see the
[Elgato Stream Deck module](https://github.com/bitfocus/companion-surface-elgato-stream-deck).

## Appearance

The layout only places controls on a grid. To describe what the device physically looks like (its
proportions, colour, artwork and the real position and shape of each control), return a
`surfaceAppearance` alongside the layout. You can also declare every model your plugin supports up
front, each with its own layout, so users can set up a surface before it is connected. Both are
covered in [Models & Appearance](./models-and-appearance.md).
