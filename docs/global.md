---
id: global
title: Global
autoLinkToOfficialDoc: false
---

This module contains various APIs & flags that are in JavaScript global scope.

## `Global.__DEV__`

This is the development flag known in JavaScript as just
[`__DEV__`](https://reactnative.dev/docs/javascript-environment).

You can use it like this:

```rescript
open ReactNative

let environmentText = if Global.__DEV__ {
  "This is development"
} else {
  "This is production"
}
```

## `Global.hermesInternal`

This is the `HermesInternal` value known in JavaScript as
[`global.HermesInternal`](https://reactnative.dev/docs/hermes).

You can use it like this:

```rescript
open ReactNative

let isHermes = () => Global.hermesInternal != None
```

## `Global.requestAnimationFrame`

Calls a function before the next repaint, with the current time in milliseconds.
See [Timers](https://reactnative.dev/docs/timers).

```rescript
let id = Global.requestAnimationFrame(timestamp => Console.log(timestamp))

Global.cancelAnimationFrame(id)
```

## `Global.requestIdleCallback`

Schedules work to run when the app is idle. It replaces `InteractionManager`.

```rescript
let id = Global.requestIdleCallback(
  deadline => {
    if deadline.timeRemaining() > 0. {
      Console.log("some work")
    }
  },
  ~options={timeout: 1000.},
)

Global.cancelIdleCallback(id)
```

## `Global.setImmediate` & `Global.queueMicrotask`

```rescript
let id = Global.setImmediate(() => Console.log("immediate"))
Global.clearImmediate(id)

Global.queueMicrotask(() => Console.log("microtask"))
```

## `Global.structuredClone`

[Deep copy](https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone)
of a value. It throws a `DOMException` for values that cannot be cloned, such as
functions.

```rescript
let copy = Global.structuredClone({"nested": {"count": 1}})
```

## `Global.DOMException`

```rescript
open ReactNative

let clone = value =>
  try {
    Some(Global.structuredClone(value))
  } catch {
  | JsExn(error) =>
    switch error->Global.DOMException.fromJsExn {
    | Some(error) => Console.warn(error->Global.DOMException.name) // "DataCloneError"
    | None => Console.warn(error)
    }
    None
  }
```

You can also create and throw one:

```rescript
let abort = () =>
  Global.DOMException.make(~message="Aborted", ~name="AbortError")->Global.DOMException.throw
```
