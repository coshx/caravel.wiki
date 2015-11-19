## Brief

In charge of watching a subscriber / webview pair. If any event is captured, it forwards it to dispatcher (except init one). Argument passed as well when `whenReady` callback is run.

## Properties

![Tumbleweed](https://media.giphy.com/media/ELOrf66Yj8GyI/giphy.gif)

## Methods

```swift
/**
 * Posts event
 * @param eventName Event's name
 */
func post(eventName: String)
```

```swift    
/**
 * Posts event with extra data
 * @param eventName Event's name
 * @param data Data to post (see documentation for supported types)
 */
func post<T>(eventName: String, data: T)
```

**NB:** Caravel is smart enough for serializing nested objects (eg. an array wrapped into a dictionary) when posting an event.

```swift    
/**
 * Subscribes to event. Callback is run with the event's name and extra data (if any).
 * @param eventName Event to watch
 * @param callback Action to run when fired
 */
func register(eventName: String, callback: (String, AnyObject?) -> Void)
```

When receiving an event, you can cast your data to the type you except. This cast is safe.

```swift    
/**
 * Subscribes to event. Callback is run on main thread with the event's name and extra data (if any).
 * @param eventName Event to watch
 * @param callback Action to run when fired
 */
func registerOnMain(eventName: String, callback: (String, AnyObject?) -> Void)
```

    
```swift    
/**
 * Unregisters subscriber from bus
 * @param subscriber Should be the same one than provided when registering.
 */
func unregister(subscriber: AnyObject)
```
