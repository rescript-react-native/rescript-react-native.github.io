---
id: backhandler
title: BackHandler
officialDoc: https://reactnative.dev/docs/backhandler
---

Android-only API to listen to the hardware back button.

## Types

### `hardwareBackPressEvent`

```rescript
type hardwareBackPressEvent = {
  @as("type") type_: string,
  timeStamp: float,
}
```

## Methods

### `exitApp`

```rescript
exitApp: unit => unit
```

### `addEventListener`

```rescript
addEventListener: (
  [#hardwareBackPress],
  hardwareBackPressEvent => nullable<bool>,
) => EventSubscription.t
```

Return `Nullable.make(true)` from the handler to prevent the default back
behavior.

```rescript
React.useEffect0(() => {
  let subscription = BackHandler.addEventListener(#hardwareBackPress, _event => {
    // handle back...
    Nullable.make(true)
  })
  Some(() => subscription->EventSubscription.remove)
})
```
