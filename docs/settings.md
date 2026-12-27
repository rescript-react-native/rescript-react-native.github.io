---
id: settings
title: Settings
officialDoc: https://reactnative.dev/docs/settings
---

iOS-only persistent settings store. A stored value can be of any JSON type.

## Methods

### `get`

Returns `None` when the key is not set.

```rescript
get: string => option<JSON.t>
```

### `set`

```rescript
set: dict<JSON.t> => unit
```

### `watchKeys`

Calls the callback when the value of one of the keys changes. Returns a token to
pass to `clearWatch`.

```rescript
watchKeys: (array<string>, unit => unit) => watchToken
```

### `clearWatch`

```rescript
clearWatch: watchToken => unit
```

## Example

```rescript
open ReactNative

Settings.set(dict{"theme": JSON.String("dark"), "launches": JSON.Number(3.)})

let theme = switch Settings.get("theme") {
| Some(String(theme)) => theme
| _ => "light"
}

let token = Settings.watchKeys(["theme"], () => Console.log(Settings.get("theme")))
Settings.clearWatch(token)
```
