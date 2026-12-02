SOAPEngine has two methods for Swift concurrency:

| Method | What you get |
|--------|--------------|
| `asyncRequestURL` | `await` the reply |
| `streamRequestURL` | the progress, then the reply, with `for try await` |

They do not block any thread. Closures of progress, [delegate](Using-the-Delegate) and [notifications](Using-Notifications) keep working with them.

## Await a reply

```swift
import Foundation
import SOAPEngine

nonisolated struct Book: Decodable, Sendable {
    let Title: String
    let Pages: String
}

/// Calls the operation `GetBook` and decodes its reply.
func fetchBook() async throws -> Book {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.setParam(1, forKey: "id")

    let result = try await soap.asyncRequestURL("https://example.com/service.asmx",
                                                soapAction: "http://example.com/GetBook")
    return try result.decode()
}
```

The names in `Book` must match the names in the reply, capital letters included, and the values are text. See [Your First Request](Your-First-Request) for the shape of replies.

`nonisolated` lets `Book` be decoded outside the main actor, also in projects where everything is on it by default.

## What the result holds

`SOAPEngine.RequestResult` belongs to one call: a later call changes nothing in it.

| Property | Content |
|----------|---------|
| `statusCode`, `response` | the HTTP reply of the server |
| `dictionary` | the reply as a dictionary, `nil` when the reply is empty |
| `data` | the same as JSON data |
| `mimeParts` | the attachments of an [MTOM](MTOM-Receive-Files) reply |
| `decode()` | the reply as your `Decodable` type |

`RequestResult` is not `Sendable`. To return a reply from a `Task`, decode it inside the task:

```swift
import Foundation
import SOAPEngine

nonisolated struct Total: Decodable, Sendable {
    let Value: String
}

func totalTask() -> Task<Total, Error> {
    Task {
        let soap = SOAPEngine()
        let result = try await soap.asyncRequestURL("https://example.com/service.asmx",
                                                    soapAction: "http://example.com/GetTotal")
        return try result.decode(Total.self)
    }
}
```

In your tests you can build a result by yourself, to try your code without a server. `decode` reads `data`:

```swift
import Foundation
import SOAPEngine

func sampleResult() -> SOAPEngine.RequestResult {
    SOAPEngine.RequestResult(statusCode: 200, data: Data(#"{"Value":"10"}"#.utf8))
}
```

You can build a failure too:

```swift
import Foundation
import SOAPEngine

func sampleError() -> SOAPEngine.RequestError {
    SOAPEngine.RequestError(statusCode: 500, underlying: URLError(.badServerResponse))
}
```

## Errors and cancel

```swift
import Foundation
import SOAPEngine

func printReply() async {
    let soap = SOAPEngine()
    do {
        let result = try await soap.asyncRequestURL("https://example.com/service.asmx",
                                                    soapAction: "http://example.com/GetBook")
        print(result.dictionary ?? [:])
    } catch is CancellationError {
        // the task was cancelled
    } catch let error as SOAPEngine.RequestError {
        print(error.statusCode, error.localizedDescription)
    } catch {
        print(error.localizedDescription)
    }
}
```

- A SOAP fault, an HTTP error, a network error or a refused request throw `SOAPEngine.RequestError`. `underlying` is the error that `didFailed` would receive. `statusCode` is not always an HTTP error: it can be 200, or an `NSURLError` code.
- A cancelled `Task` cancels **its call only** and throws `CancellationError`. A task cancelled before the call sends nothing.
- `soap.cancel()` cancels every call of the engine: each `await` throws `RequestError` with `NSURLErrorCancelled`. A task that was cancelled too throws `CancellationError`.
- An error of `decode` is thrown to you: it does not reach `didFailed`.

## Follow the progress

```swift
import Foundation
import SOAPEngine

func download(show: (Double) -> Void) async throws -> [String: Any]? {
    let soap = SOAPEngine()
    var reply: [String: Any]?

    for try await event in soap.streamRequestURL("https://example.com/service.asmx",
                                                 soapAction: "http://example.com/GetFile") {
        switch event {
        case .didSendDataSize:
            break
        case .didReceiveDataSize(let current, let total):
            if total > 0 { show(Double(current) / Double(total)) }
        case .didComplete(let result):
            reply = result.dictionary
        }
    }
    // a cancelled task ends the loop without an error
    try Task.checkCancellation()
    return reply
}
```

- The request starts when you call `streamRequestURL`. In a task cancelled already, nothing is sent.
- `.didComplete` is always the last event. A slow reader may miss progress events, never the reply.
- A cancelled `Task` ends the loop **without** an error: use `Task.checkCancellation()` after it.
- If you leave the loop early, release the stream: the call is cancelled when the stream is released.

## With the other channels

| What | While you use `await` |
|------|------------------------|
| `didComplete`, `didFailed` | **not** called: you get the reply, or the error, from `await` |
| closures of progress, sizes and MIME parts | called |
| `didBeforeSendingURLRequest`, `didResponseCode`, `didBeforeParsingResponseData` | called, and not `async`: do asynchronous work, such as getting a token, before the request |
| delegate | called, also for the reply and the errors; its methods may run after your `await` returns |
| notifications | posted; `NotificationCenter.default.notifications(named:)` reads them (with `object:` set to the engine, Swift 6 gives a warning) |

Closures and delegate still arrive on a background thread.

## Parameters

- `setParam` and the call stay together when they run on the same actor with no `await` between them.
- As with the other methods, do not change one engine on one thread while another starts a call.
- Use one engine for each screen or task, not `SOAPEngine.share`.

## Use it in SwiftUI

```swift
import SwiftUI
import SOAPEngine

struct BookView: View {
    let load: () async throws -> String
    @State private var text = "Loading…"

    var body: some View {
        Text(text)
            .task {
                do {
                    text = try await load()
                } catch {
                    text = error.localizedDescription
                }
            }
    }
}
```

SwiftUI cancels the `.task` when the view disappears, and the request is cancelled with it.

---

**Next:** [Reading a WSDL](Reading-a-WSDL)
