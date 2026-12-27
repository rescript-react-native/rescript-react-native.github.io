---
id: ref
title: Refs
officialDoc: https://react.dev/learn/manipulating-the-dom-with-refs
---

Each component module has a typed `useRef` hook. Pass the ref directly to the `ref`
prop:

```rescript
open ReactNative

@react.component
let make = () => {
  let inputRef = TextInput.useRef()

  React.useEffect0(() => {
    inputRef.current->Nullable.forEach(input => input->TextInput.focus)
    None
  })

  <TextInput ref=inputRef />
}
```

`TextInput.ref` is the type of the ref, `TextInput.element` the type of the element.
`React.useRef(Nullable.null)` works too.

## Callback refs

```rescript
<View ref={Ref.callback(element => Console.log(element))} />
```

With `callbackWithCleanup`, the callback returns a cleanup function, called when the
element is detached:

```rescript
<View
  ref={Ref.callbackWithCleanup(element => {
    Console.log2("attached", element)
    () => Console.log("detached")
  })}
/>
```
