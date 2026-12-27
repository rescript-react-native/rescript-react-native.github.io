---
id: view
title: View
officialDoc: https://reactnative.dev/docs/view
---

The most fundamental building block. Accepts layout / view style props via
[`Style.s`](/docs/style), accessibility props, gesture responder handlers, and
W3C pointer events (`onPointerDown`, …).

```rescript
open ReactNative
open Style

<View
  style={s({flex: 1., padding: 16.->dp, backgroundColor: "white"})}
  onPointerDown={_ => Console.log("pointer down")}>
  <Text> {"Hello"->React.string} </Text>
</View>
```

## Safe area insets

`experimental_onSafeAreaInsetsChange` is called with the safe area insets of the
view when they change:

```rescript
<View
  experimental_onSafeAreaInsetsChange={({nativeEvent: {insets}}) => Console.log(insets.top)}
/>
```

## Web props

With [`react-native-web`](https://github.com/necolas/react-native-web), views, `Text`,
`TextInput` and `Pressable` also accept:

- `title`, `lang` and `dir`
- `dataSet`, rendered as `data-*` attributes
- `href` and `hrefAttrs`
- `aria-*` props such as `ariaDescribedby`, `ariaCurrent` or `ariaInvalid`
- `onWheel`, `onAuxClick`, and the mouse and keyboard handlers

```rescript
<View title="More details" lang="en" dataSet={dict{"testid": "details"}} />
```
