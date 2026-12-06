---
title: Reporting Input and Variables
sidebar_label: Input & Variables
sidebar_position: 17
description: Sending button, encoder and other input back to Companion via SurfaceContext.
---

The other half of a surface is input. When the user interacts with the hardware, you report it back
to Companion through the **`SurfaceContext`** you were given in
[`openSurface()`](./the-surface-instance.md). Hold onto that context in your surface instance.

## Button and encoder events

Map each physical control to its [layout](./layout.md) `controlId`, then call the matching context
method:

```typescript
// In your device's event handlers:
this.context.keyDownById('0/2') // press
this.context.keyUpById('0/2') // release
// or, if your hardware only signals a single "click":
this.context.keyDownUpById('0/2')

// Encoders / rotary controls:
this.context.rotateLeftById('0/2')
this.context.rotateRightById('0/2')
```

Report both down and up where the hardware distinguishes them — many user configurations rely on
press-and-hold behaviour.

### Reporting several steps at once

If your hardware reports accumulated movement, or polling coalesces several detents into one report,
you don't have to emit a call per step. `rotateLeftById` and `rotateRightById` take an optional
`amount`, and `rotateById` takes a signed `delta`:

```typescript
// Three steps to the left, as one event
this.context.rotateLeftById('0/2', 3)

// Or as a signed delta: negative is leftward, positive is rightward
this.context.rotateById('0/2', -3)
```

`amount` is treated as a magnitude — the direction comes from the method name, so a negative number
won't reverse it. `delta` must be a non-zero finite number. Both require `@companion-surface/base`
v1.4; see the [changelog](../api-changes/v1.4.md#rotate-delta).

## Page changing

If your surface drives page changes itself (for example a swipe gesture), enable it by setting
`canChangePage` in [`registerProps`](./the-surface-instance.md) and call `context.changePage(forward)`.
The user must opt in to this in the surface settings before Companion accepts it.

## Transfer variables

Buttons aside, surfaces often have non-button values to exchange — a T-bar position, a battery
level, or LEDs next to a control. These are modelled as **transfer variables**, declared in
`registerProps.transferVariables`. Values the surface produces are sent with
`context.sendVariableValue(name, value)`; values the surface consumes arrive via your instance's
`onVariableValue(name, value)` method. Values are typed as `JsonValue | undefined` (since
`@companion-surface/base` v1.5), so check the type of what you receive, and handle `undefined`
for a value that isn't currently set. See the
[generated reference](https://bitfocus.github.io/companion-surface-api/) for the exact direction
semantics of `input` vs `output` variables.

How these show up for the user is worth knowing:

- For values the surface **produces** (e.g. a T-bar), the user can store the value into a Companion
  custom variable and then use it however they like.
- For values the surface **consumes** (e.g. an LED), the user provides a Companion expression that
  drives the value, and Companion pushes the result to your surface.

## Configuration fields

If your surface needs user configuration, define `configFields` in `registerProps` using the
standard Companion input field types (`textinput`, `dropdown`, `number`, `checkbox`,
`static-text`). Companion renders them and calls your instance's `updateConfig(config)` when they
change, passing the values as a `JsonObject`. These are the same field definitions used by connection modules — see
[Input Field Types](../../module-development/connection-basics/input-field-types.md) for the field
shapes (note surfaces support a subset).

For a worked example of translating raw HID input into Companion events, see the
[Elgato Stream Deck module](https://github.com/bitfocus/companion-surface-elgato-stream-deck).

## Feedback on presses {#control-events}

When the user presses a control, only Companion knows whether that press actually did anything.
Your surface can ask to be told, so it can confirm the press to the user: a haptic click on a
Loupedeck, or a flash of the key on an X-keys. This requires `@companion-surface/base` v1.5; see the
[changelog](../api-changes/v1.5.md#control-events).

It is optional, and not useful for most surfaces. To opt in, list the events your surface can show in `controlEvents` in
[`registerProps`](./the-surface-instance.md), and implement `controlEvent` on your
`SurfaceInstance`:

```typescript
import type { ControlId, SurfaceControlEvent } from '@companion-surface/base'

// in openSurface()
registerProps: {
  // ...
  controlEvents: ['press', 'hold'],
}

// in your SurfaceInstance
async controlEvent(controlId: ControlId, event: SurfaceControlEvent): Promise<void> {
  switch (event) {
    case 'press':
      // e.g. a short haptic click
      break
    case 'hold':
      // e.g. a longer buzz, or a flash of the key
      break
    // Ignore anything unrecognised, more events may be added in future
  }
}
```

There are two events so far:

- **`press`**: a press of the control ran an action group, either on press or on release.
- **`hold`**: an action group set to run while the control is held has fired, and the control is
  still held.

How you show an event is up to you. If your hardware can only give feedback for the whole device,
ignore the `controlId`. Only the events you list are sent; omitting `controlEvents` or leaving it
empty means none are. If you list any events, you must also implement `controlEvent`.

Events are best-effort. Companion doesn't wait for `controlEvent` to finish or retry it, and any
error it throws is logged. No events are sent before the surface is ready, while it is
[locked](./locking-and-pincode.md), or after it is closed. Users choose which action groups send
events with the **Surface cue** setting on each group.
