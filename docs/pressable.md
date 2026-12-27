---
id: pressable
title: Pressable
officialDoc: https://reactnative.dev/docs/pressable
---

Pressable is a Core Component wrapper that can detect various stages of press interactions on any of it's defined children.

## How it works

On an element wrapped by `Pressable`:

1. `onPressIn` is called when a press is activated.
2. `onPressOut` is called when the press gesture is deactivated.

You can read more about this [on the official Pressable documentation](https://reactnative.dev/docs/pressable).

## Example

```rescript
open ReactNative
open Style

@react.component
let make = () =>
  <Pressable
    onPress={_ => Console.log("Pressed")}
    style={({pressed}) =>
      s({backgroundColor: pressed ? "rgb(210, 230, 255)" : "white"})}>
    {({pressed}) =>
      <Text> {(pressed ? "Pressed!" : "Press Me")->React.string} </Text>}
  </Pressable>
```

## Web

With `react-native-web`, `Pressable` also accepts the
[web props of views](/docs/view/#web-props), `type_` (`#button`, `#reset` or
`#submit`), `delayPressIn` and `delayPressOut`:

```rescript
<Pressable role=#button type_=#submit title="Send the form">
  {_ => <Text> {"Send"->React.string} </Text>}
</Pressable>
```
