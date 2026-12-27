---
id: platform
title: Platform
officialDoc: https://reactnative.dev/docs/platform-specific-code
---

## `Platform.os`

React Native provides a module that detects the platform in which the app is
running. You can use the detection logic to implement platform-specific code.
Use this option when only small parts of a component are platform-specific.

```rescript
if Platform.os === #ios {
  Console.log("Running on iOS")
}
```

`Platform.os` can be

- `#ios` when running on iOS
- `#android` when running on Android
- `#web` when running on the web (via
  [`react-native-web`](https://github.com/necolas/react-native-web))
- `#macos` or `#windows` when running on these out-of-tree platforms

⚠️ _Do not `switch` on `Platform.os`: it prevents Metro from removing the code of
the other platforms. Use `if` or a ternary expression instead._

For conditional style depending on the platform, you can do the following:

```rescript
open Style

let styles = StyleSheet.create({
  "wrapper": s({width: (Platform.os === #ios ? 100. : 200.)->pct}),
})
```

## `Platform.version`

A string on iOS (e.g. `"18.0"`), the API level on Android (e.g. `35`).

```rescript
@unboxed
type version = String(string) | Number(float)
```

```rescript
let supportsWordBreak = switch Platform.version {
| Number(apiLevel) => apiLevel >= 33.
| String(_) => false
}
```

## Other flags

`Platform.isPad`, `Platform.isTV`, `Platform.isVision` and `Platform.isTesting`
are booleans.

## `Platform.select`

_⚠️ Unsupported._

This feature isn't relevant with ReScript. Instead you can do the following:

```rescript
open Style

let styles = StyleSheet.create({
  "wrapper": s({
    width: (
      if Platform.os === #ios {
        100.
      } else if Platform.os === #android {
        200.
      } else {
        150.
      }
    )->pct,
  }),
})
```

Also since spreading things in ReScript is not supported (because of the
unsafety aspect), it's even less relevant to have this binding.
