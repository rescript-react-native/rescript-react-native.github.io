---
id: statusbar
title: StatusBar
officialDoc: https://reactnative.dev/docs/statusbar
---

## Component

```rescript
type barStyle = [#default | #auto | #"light-content" | #"dark-content"]

type showHideTransition = [#fade | #none | #slide]
```

`#auto` follows the current color scheme.

```rescript
<StatusBar animated=true barStyle=#"dark-content" hidden=false />
```

⚠️ _`backgroundColor`, `translucent` and `networkActivityIndicatorVisible` have been
removed from React Native. Android apps are displayed edge-to-edge: draw a `View`
behind the status bar if you need a background color._

## Imperative API

```rescript
StatusBar.setHidden(true)
StatusBar.setHidden(true, ~animation=#fade)

StatusBar.setBarStyle(#"light-content")
StatusBar.setBarStyle(#"light-content", ~animated=true)

StatusBar.currentHeight // nullable<float>, Android only
```

### Stack entries

```rescript
let entry = StatusBar.pushStackEntry({barStyle: #"light-content"})
let nextEntry = StatusBar.replaceStackEntry(entry, {hidden: true})
StatusBar.popStackEntry(nextEntry)
```

## Vertical status bar (iOS)

Edge of the screen on which the status bar is displayed when it is vertical, `null`
when it is horizontal.

```rescript
type verticalBarEdgeIOS = [#leading | #trailing]

getVerticalBarEdgeIOS: unit => Nullable.t<verticalBarEdgeIOS>
useVerticalBarEdgeIOS: unit => Nullable.t<verticalBarEdgeIOS>
```

`useVerticalBarEdgeIOS` is a hook that re-renders when the edge changes.
