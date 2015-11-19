## Brief 

Main class of the library. Dispatches events among buses.

## Properties

```swift
/**
 * Current name
 */
var name: String
```

## Methods

```swift
/**
 * Returns default bus
 * @param subscriber Subscriber
 * @param webView WebView to watch
 * @param whenReady Action to run when JS counterpart is ready
 */
static func getDefault(subscriber: AnyObject, webView: UIWebView, whenReady: (EventBus) -> Void) -> Caravel
```

```swift
/**
 * Returns default bus and run callback on main thread
 * @param subscriber Subscriber
 * @param webView WebView to watch
 * @param whenReadyOnMain Action to run when JS counterpart is ready
 */
static func getDefault(subscriber: AnyObject, webView: UIWebView, whenReadyOnMain: (EventBus) -> Void) -> Caravel
```

```swift    
/**
 * Returns custom bus
 * @param subscriber Subscriber
 * @param name Bus name
 * @param webView WebView to watch
 * @param whenReady Action to run when JS counterpart is ready
 */
static func get(subscriber: AnyObject, name: String, webView: UIWebView, whenReady: (EventBus) -> Void) -> Caravel
```

```swift    
/**
 * Returns custom bus and run callback on main thread
 * @param subscriber Subscriber
 * @param name Bus name
 * @param webView WebView to watch
 * @param whenReadyOnMain Action to run when JS counterpart is ready
 */
static func get(subscriber: AnyObject, name: String, webView: UIWebView, whenReadyOnMain: (EventBus) -> Void) -> Caravel
```
