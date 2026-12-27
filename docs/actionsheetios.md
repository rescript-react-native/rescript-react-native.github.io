---
id: actionsheetios
title: ActionSheetIOS
officialDoc: https://reactnative.dev/docs/actionsheetios
---

iOS-only action sheet / share sheet.

## `showActionSheetWithOptions`

```rescript
ActionSheetIOS.showActionSheetWithOptions(
  {
    options: ["Cancel", "Delete"],
    cancelButtonIndex: 0,
    destructiveButtonIndex: [1],
    title: "Confirm",
  },
  buttonIndex => Console.log(buttonIndex),
)
```

## `showShareActionSheetWithOptions`

```rescript
ActionSheetIOS.showShareActionSheetWithOptions(
  {url: "https://rescript-lang.org", message: "ReScript"},
  error => Console.warn(error.message),
  (completed, activityType) => Console.log((completed, activityType)),
)
```

The failure callback receives a `{domain, code, userInfo, message}` record. In the
success callback, `activityType` is a `nullable<string>` (`null` when sharing was
cancelled).

## `dismissActionSheet`

```rescript
ActionSheetIOS.dismissActionSheet()
```
