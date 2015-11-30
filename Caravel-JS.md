```typescript
/**
 * Returns current name
 */
function getName(name: string)
```

```typescript
/**
 * Posts event on bus. Data are optional
 */
function post(name: string, data: any)
```

```typescript
/**
 * Subscribes to desired event
 * @param name Event name
 * @param callback Callback to run with event name and optional data 
 */
function register(name: string, callback: (string, any) => void)
```

```typescript
/**
 * Provides default bus
 */
static function getDefault()
```

```typescript
/**
 * Provides custom bus
 */
static function get(name: string)
```
