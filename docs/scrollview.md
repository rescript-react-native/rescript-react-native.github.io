---
id: scrollview
title: ScrollView
officialDoc: https://reactnative.dev/docs/scrollview
---

## Props

### `fadingEdgeLength`

_Android only_: the same length at both edges, or a different one at each edge.

```rescript
@unboxed
type fadingEdgeLength = Length(float) | StartEnd({start: float, end: float})
```

```rescript
<ScrollView fadingEdgeLength={Length(20.)} />
<ScrollView fadingEdgeLength={StartEnd({start: 0., end: 20.})} />
```

## Methods

### `scrollTo`

Scrolls to a given `x`, `y` offset, either immediately or with animation
(`animated`).

```rescript
type scrollToOptions = {
  x?: float,
  y?: float,
  animated?: bool,
}

scrollTo: (element, scrollToOptions) => unit
```

#### Example

```rescript
open ReactNative

@react.component
let make = () => {
  let scrollViewRef = ScrollView.useRef()

  <ScrollView ref=scrollViewRef>
    <TouchableOpacity
      onPress={_ =>
        switch scrollViewRef.current->Nullable.toOption {
        | Some(scrollView) =>
          scrollView->ScrollView.scrollTo({x: 0., y: 0., animated: true})
        | None => ()
        }}>
      <Text> {"ScrollTo 0, 0"->React.string} </Text>
    </TouchableOpacity>
  </ScrollView>
}
```

### `scrollToEnd`

Scrolls to the end of the `ScrollView` (bottom for vertical, right for
horizontal). Optional animation options:

```rescript
type scrollToEndOptions = {animated?: bool}

scrollToEnd: (element, ~options: scrollToEndOptions=?) => unit
```

```rescript
scrollView->ScrollView.scrollToEnd(~options={animated: true})
```

### `flashScrollIndicators`

```rescript
flashScrollIndicators: element => unit
```
