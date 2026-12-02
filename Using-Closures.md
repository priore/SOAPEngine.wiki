A **closure** is a block of code that you give to the library, to be run later. It is the most common way to receive a reply.

## Example

```swift
import SOAPEngine

func callWithClosures() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true

    soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, status) in
        print("reply", status, result ?? [:])
    }

    soap.didFailed { @Sendable status, error in
        print("error", status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetBook")
}
```

## All the closures

| Method | Called |
|--------|--------|
| `didBeforeSendingURLRequest` | before sending: you can change the request |
| `didSendDataSize` / `didSendedProgress` | while the request is being sent |
| `didResponseCode` | when the server starts to answer; return `false` to stop |
| `didReceiveDataSize` / `didReceivedProgress` | while the reply arrives |
| `didBeforeParsingResponseData` | with the raw reply, before it is read |
| `didMimeParts` | with the attachments of an MTOM reply |
| `didComplete` | with the result |
| `didFailed` | with an error |

More details:

- `didBeforeSendingURLRequest`, `didResponseCode` and `didBeforeParsingResponseData`: see [Change the request, queues and cache](Advanced-Request-Control).
- The progress ones: see [Progress and timeouts](Progress-and-Timeouts).
- `didMimeParts`: see [MTOM: receive files](MTOM-Receive-Files).

## Rules

- **Set closures before `requestURL`.** A request keeps those that exist when it starts.
- There is **one closure per event**: setting it again replaces the earlier one.
- `didComplete` accepts the result type that you write: `SOAPEngine.Dictionary?`, `String?` (JSON), `Data?` (JSON) or your `Decodable` type.
- Closures run on a **background thread**: see [Threads and updating the UI](Threads-and-the-Main-Queue).
- The engine keeps its closures. If a closure uses the engine itself, capture it as `[weak soap]`.
- You do not need to keep the engine alive yourself: it lives until its requests end.

## The same engine for several requests

Each request uses the closures set when it started:

```swift
import SOAPEngine

func twoRequests() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true

    soap.setParam("Anna", forKey: "name")

    soap.didComplete { @Sendable (r: SOAPEngine.Dictionary?, _) in
        print("first", r ?? [:])
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/SayHello")

    soap.setParam("Luca", forKey: "name")

    soap.didComplete { @Sendable (r: SOAPEngine.Dictionary?, _) in
        print("second", r ?? [:])
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/SayHello")
}
```

---

**Next:** [Delegate](Using-the-Delegate)
