This document describes the Event System used in Rusk.

## Event Target
```rust
enum Target {
    Contract(String), // 0x01
    Host(String).     // 0x02
    Debugger(String)  // 0x03
}
```

## Event
```rust
struct Event<T> {
    cancelable: bool,
    capturable: bool,
    data: T,
    target: Target,
    topic: &'static str.
}
```

### Event's serialization
| Field | Type | Description |
| ----- |  ----- | ----- |
| event's flags | `u8` | The event's boolean flag (e.g. `cancelable`, `capturable`) |
| target's type | `u8`| The target's type |
| target's name length | `u32` | little endian |
| target's name | `[u8]` | bytes represent the name of the target in utf-8 |
| event's topic length | `u32` | little endian |
| event's topic | `[u8]` | bytes represent the topic of the target in utf-8 |
| data | `[u8]` | bytes represent the data of this event |

## Request
```rust
struct Request {
    headers: HashMap<String, String>,
    event: Event
}
```

### Request's serialization
| Field | Type | Description |
| ----- |  ----- | ----- |
| headers' length | `u32`| The length of the headers  |
| headers | `[u8]` | bytes represent the headers of the request in JSON format |
| event | `[u8]` | See [event's serialization](#events-serialization)

