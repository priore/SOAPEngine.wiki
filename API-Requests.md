How to send a request.

- The address is a `String` or a `URL`.
- `soapAction` is required.
- A text (`String`) address ending with `?wsdl`, with the name of an operation as `soapAction`, reads the WSDL first.

## Functions

```text
requestURL(_ asmxURL: Any?, soapAction: String? = nil)
syncRequestURL<T>(_ asmxURL: Any, soapAction: String) throws -> T?
asyncRequestURL(_ asmxURL: Any, soapAction: String? = nil) async throws -> SOAPEngine.RequestResult
streamRequestURL(_ asmxURL: Any, soapAction: String? = nil) -> AsyncThrowingStream<SOAPEngine.RequestEvent, Error>
cancel()
```

| Function | Description |
|----------|-------------|
| `requestURL` | Sends the request. The reply goes to the closures, the delegate and the notifications |
| `syncRequestURL` | Blocks the calling thread until the reply: do not call it on the main thread. It returns the same types as `didComplete` and throws on a failure, an HTTP status of 400 or more, a cancellation or a timeout. See [Synchronous requests](Synchronous-Requests) |
| `asyncRequestURL` | `async` form. It throws `RequestError`, or `CancellationError` when the `Task` is cancelled. The closures `didComplete` and `didFailed` are not called; the delegate methods and the notifications are |
| `streamRequestURL` | `async` form that also gives the progress. The last event is `didComplete`. See [SwiftUI and async/await](Using-SOAPEngine-with-SwiftUI-and-Async-Await) |
| `cancel()` | Cancels every call in flight. A cancelled call reports nothing more, except events already being delivered. A sync call throws, an async call throws `RequestError` (`NSURLErrorCancelled`) and a stream ends with that error |

| Argument | Example value |
|----------|---------------|
| `asmxURL` | `"https://example.com/service.asmx"` |
| `soapAction` | `"http://example.com/SayHello"` |

## Example

```swift
import SOAPEngine

func load() async throws {
    let soap = SOAPEngine()
    soap.setParam("Anna", forKey: "name")
    let result = try await soap.asyncRequestURL("https://example.com/service.asmx",
                                                soapAction: "http://example.com/SayHello")
    print(result.statusCode)
}
```

---

**Next:** [Closures, delegate and notifications](API-Callbacks-and-Delegate)
