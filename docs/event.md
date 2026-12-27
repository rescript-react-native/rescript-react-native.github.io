---
id: event
title: Event
officialDoc: https://github.com/facebook/react-native/blob/main/packages/react-native/Libraries/Types/CoreEventTypes.js
---

These are the types of objects returned in event callbacks. Concrete aliases
(`layoutEvent`, `pressEvent`, …) are `syntheticEvent<'payload>` /
`responderSyntheticEvent<'payload>` records.

## Parametrised Types

### `syntheticEvent<'payload>`

```rescript
type syntheticEvent<'payload> = {
  bubbles: option<bool>,
  cancelable: option<bool>,
  currentTarget: DOMAPI.anyElement,
  defaultPrevented: option<bool>,
  dispatchConfig: registrationName,
  eventPhase: option<float>,
  isTrusted: option<bool>,
  nativeEvent: 'payload,
  target: nullable<DOMAPI.anyElement>,
  timeStamp: float,
  \"type": option<string>,
}
```

`target` and `currentTarget` are native elements.

### `responderSyntheticEvent<'payload>`

Same fields as `syntheticEvent`, plus `touchHistory`.

### Methods

Each event module (`Event.PressEvent`, `Event.LayoutEvent`, …) has helpers such as
`preventDefault`, `stopPropagation`, `persist`, etc.

```rescript
<Pressable onPress={event => event->Event.PressEvent.stopPropagation} />
```

### Define an event module

`Event.SyntheticEvent` and `Event.ResponderSyntheticEvent` define the type and
the methods of an event from its payload, for example to write bindings:

```rescript
module MyEvent = {
  type payload = {value: string}

  include Event.SyntheticEvent({type _payload = payload})
}

type handler = MyEvent.t => unit
```

## Types

### `layoutEvent`

`nativeEvent.layout` is a `Layout.rectangle` (`x`, `y`, `width`, `height`).

### `pressEvent`

Responder event whose payload includes `locationX` / `locationY`, `pageX` /
`pageY`, `touches`, `changedTouches`, etc.

### `scrollEvent`

Payload uses shared layout types:

```rescript
type payload = {
  contentInset: Layout.insets,
  contentOffset: Layout.point,
  contentSize: Layout.size,
  layoutMeasurement: Layout.size,
  velocity: option<Layout.point>,
  zoomScale: option<float>, // iOS
  targetContentOffset: option<Layout.point>, // in `onScrollEndDrag`
}
```

### `safeAreaInsetsChangeEvent`

Received by the `experimental_onSafeAreaInsetsChange` prop of views.

```rescript
type payload = {insets: Layout.insets}
```

### `switchChangeEvent`

```rescript
type payload = {value: bool}
```

### `targetEvent`

```rescript
type payload = {target: int}
```

### `textLayoutEvent`

```rescript
type payload = {
  lines: array<{
    ...Layout.rectangle,
    ascender: float,
    capHeight: float,
    descender: float,
    text: string,
    xHeight: float,
  }>,
}
```

### `pointerEvent`

W3C pointer event payload (`pointerId`, `pointerType`, coordinates, modifiers,
…). See also `View.pointerEventProps`.

### `blurEvent` / `focusEvent`

Payload: `{target: float}`.
