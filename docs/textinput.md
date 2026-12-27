---
id: textinput
title: TextInput
officialDoc: https://reactnative.dev/docs/textinput
---

```rescript
let (text, setText) = React.useState(() => "")

<TextInput
  value=text
  onChangeText={v => setText(_ => v)}
  placeholder="Type here"
  style={Style.s({borderWidth: 1., padding: 8.->Style.dp})}
/>
```

Events include `onChange`, `onEndEditing`, `onSubmitEditing`,
`onContentSizeChange`, etc. (see binding for full props).

## Submit behavior

`submitBehavior` defines what the return key does. It replaces `blurOnSubmit`, which
has been removed from React Native.

```rescript
type submitBehavior = [#submit | #blurAndSubmit | #newline]
```

```rescript
<TextInput submitBehavior=#submit onSubmitEditing={_ => Console.log("submitted")} />
```

## Focus

```rescript
open ReactNative

@react.component
let make = () => {
  let inputRef = TextInput.useRef()

  <View>
    <TextInput ref=inputRef />
    <Button
      title="Focus"
      onPress={_ => inputRef.current->Nullable.forEach(input => input->TextInput.focus)}
    />
  </View>
}
```
