---
id: animated
title: Animated
officialDoc: https://reactnative.dev/docs/animated
---

ReScript bindings mirror the React Native Animated API (`Value`, `ValueXY`,
`timing` / `spring` / `decay`, `parallel`, `sequence`, `loop`,
`Animated.View` / `Text` / `Image` / `ScrollView`, interpolation, …).

```rescript
open ReactNative
open Animated

@react.component
let make = () => {
  let fade = useAnimatedValue(~initialValue=0.)

  React.useEffect0(() => {
    timing(
      fade,
      {
        toValue: Value.Timing.fromRawValue(1.),
        duration: 500.,
        useNativeDriver: true,
      },
    )->start
    None
  })

  <View style={Style.s({opacity: fade->StyleProp.float})}>
    <Text> {"Fade in"->React.string} </Text>
  </View>
}
```

With `open Animated`, `View` refers to `Animated.View`.

## Hooks

```rescript
let opacity = Animated.useAnimatedValue(~initialValue=0.)
let position = Animated.useAnimatedValueXY(~initialValue={"x": 0., "y": 0.})
let color = Animated.useAnimatedColor(~initialValue=String("red"))
```

## Interpolation

Animated values are typed by their output. `fromFloatArray` gives a number value,
`fromStringArray` a string value:

```rescript
open ReactNative

let scroll = Animated.Value.create(0.)

let opacity = scroll->Animated.Value.interpolate({
  inputRange: [0., 200.],
  outputRange: [1., 0.]->Animated.Interpolation.fromFloatArray,
  extrapolate: #clamp,
})

let rotate = scroll->Animated.Value.interpolate({
  inputRange: [0., 200.],
  outputRange: ["0deg", "90deg"]->Animated.Interpolation.fromStringArray,
})

let style = Style.s({
  opacity: opacity->Animated.StyleProp.float,
  transform: [Style.rotate(~rotate=rotate->Animated.StyleProp.angle)],
})
```

| `Animated.StyleProp` | Accepts |
| --- | --- |
| `float` | number values |
| `angle`, `color` | string values |
| `size`, `margin` | number or string values |
| `animatedColor` | an `Animated.Color.t` |

## Composition

```rescript
open ReactNative

let value = Animated.Value.create(0.)

let to = toValue =>
  Animated.timing(
    value,
    {toValue: Animated.Value.Timing.fromRawValue(toValue), useNativeDriver: true},
  )

Animated.parallel([to(1.), to(0.)])->Animated.start
Animated.parallel([to(1.), to(0.)], ~config={stopTogether: false})->Animated.start
Animated.loop(Animated.sequence([to(1.), to(0.)]), ~config={iterations: 3})->Animated.start
```

See
[`src/apis/Animated.res`](https://github.com/rescript-react-native/rescript-react-native/blob/main/src/apis/Animated.res)
for the full surface.
