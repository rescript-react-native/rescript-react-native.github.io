---
id: errorutils
title: ErrorUtils
autoLinkToOfficialDoc: false
---

Global handler for uncaught JavaScript errors.

```rescript
type handler = (JsExn.t, bool) => unit
```

The second argument tells if the error is fatal.

```rescript
let defaultHandler = ErrorUtils.getGlobalHandler()

ErrorUtils.setGlobalHandler((error, isFatal) => {
  Console.log2("Uncaught error", error->JsExn.message)
  defaultHandler(error, isFatal)
})
```

`ErrorUtils.reportError` and `ErrorUtils.reportFatalError` pass an error to the
global handler.
