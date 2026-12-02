`syncRequestURL` waits for the reply and returns it, like an ordinary function. It **blocks the thread** that calls it.

> **Never call it on the main thread:** the user interface would freeze.

## Example

```swift
import Foundation
import SOAPEngine

func loadBookInBackground() {
    DispatchQueue.global().async {
        let soap = SOAPEngine()
        soap.actionNamespaceSlash = true
        do {
            let book: SOAPEngine.Dictionary? = try soap.syncRequestURL(
                "https://example.com/service.asmx",
                soapAction: "http://example.com/GetBook")
            print(book ?? [:])
        } catch {
            print(error.localizedDescription)
        }
    }
}
```

You choose the result type with the type of the variable: `SOAPEngine.Dictionary?`, `String?`, `Data?` or a `Decodable` type.

## Errors

It throws for:

- SOAP faults
- HTTP errors
- network errors
- decoding errors
- cancel (`NSURLErrorCancelled`)
- timeout (`NSURLErrorTimedOut`)

A request that sends and receives nothing for longer than `requestTimeout`, plus a few seconds, ends with a timeout.

## Good to know

- It does not replace the closures `didComplete` and `didFailed` that you set on the engine.
- You can call it from a callback of the engine.
  - When the callback runs on `requestQueue` or `parsingQueue`, that call uses neither: its hooks, progress closures and delegate calls arrive on other queues.
  - If you keep one of those queues busy in another way, for example inside a `sync` of another queue, it ends with *"The request did not complete in time!"*.
- For `await`, use [SwiftUI and async/await](Using-SOAPEngine-with-SwiftUI-and-Async-Await).

---

**Next:** [Threads and updating the UI](Threads-and-the-Main-Queue)
