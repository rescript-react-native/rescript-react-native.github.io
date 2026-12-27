---
id: text
title: Text
wip: true
---

## Example

```rescript
open ReactNative
open Style

let styles = StyleSheet.create({
  "title": s({fontSize: 24., fontWeight: #600}),
})

<Text style={styles["title"]}> {"Hello World"->React.string} </Text>
```

## Line breaks (Android 13+)

`lineBreak` and `wordBreak` match the CSS properties of the same name.

```rescript
type lineBreak = [#auto | #loose | #normal | #strict]

type wordBreak = [#normal | #"auto-phrase"]
```

```rescript
<Text lineBreak=#strict wordBreak=#"auto-phrase"> {"東京都の天気"->React.string} </Text>
```
