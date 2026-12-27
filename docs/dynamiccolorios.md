---
id: dynamiccolorios
title: DynamicColorIOS
officialDoc: https://reactnative.dev/docs/dynamiccolorios
---

DynamicColorIOS takes a record with two keys, `dark` and `light`, and optional high contrast variants. These correspond to the colors you want to use for "light mode" and "dark mode" on iOS.

## Types

```rescript
type t = {
  dark: Color.t,
  light: Color.t,
  highContrastLight?: Color.t,
  highContrastDark?: Color.t,
}
```

## Methods

### `make`

`make` takes a record with `dark` and `light`, and returns a color corresponding to the user's dark mode configuration.

```rescript
make: t => Color.t
```

## Example

```rescript
open ReactNative

let labelColor = DynamicColorIOS.make({light: "black", dark: "white"})
```
