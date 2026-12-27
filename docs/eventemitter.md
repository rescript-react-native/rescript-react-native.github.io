---
id: eventemitter
title: EventEmitter
---

A JavaScript event emitter. `addListener` returns an
[`EventSubscription`](/docs/eventsubscription).

```rescript
let emitter = EventEmitter.make()

let sub = emitter->EventEmitter.addListener("saved", id => Console.log(id))

emitter->EventEmitter.emit("saved", 42)
emitter->EventEmitter.listenerCount("saved") // int
sub->EventSubscription.remove
emitter->EventEmitter.removeAllListeners(~eventType="saved")
```

## `DeviceEventEmitter`

The global emitter, which also receives the events sent by native code.

```rescript
let sub = DeviceEventEmitter.addListener("onSomething", payload => Console.log(payload))

DeviceEventEmitter.emit("onSomething", "payload")
sub->EventSubscription.remove
```
