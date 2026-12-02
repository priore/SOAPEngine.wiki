One engine can run several requests at the same time, and you can cancel them.

## The simplest way: one engine for each request

```swift
import SOAPEngine

func loadTwoThings() {
    for operation in ["GetBook", "GetBooks"] {
        let soap = SOAPEngine()
        soap.actionNamespaceSlash = true

        soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, _) in
            print(operation, result ?? [:])
        }

        soap.didFailed { @Sendable status, _ in
            print(operation, "failed", status)
        }

        soap.requestURL("https://example.com/service.asmx",
                        soapAction: "http://example.com/\(operation)")
    }
}
```

## One engine for many requests

A request keeps a copy of the settings, parameters, closures and delegate that the engine had when it started. A later change is for later requests.

- Prepare each request completely, then call `requestURL`.
- Do not change the engine on one thread while another thread starts a request.
- Objects that you put in `header` or `envelope` are not copied: do not change them while a request runs.
- These show the **latest request that ended**:
  - `statusCode`
  - `response`
  - `mimeParts`
  - `stringValue()`
- These show the latest request prepared:
  - `soapAction`
  - `methodName`
  - `currentRequestURL`
- With several requests, use what the callbacks give you.

## Cancel

```swift
import SOAPEngine

final class Search {
    private let soap = SOAPEngine()

    func search(_ text: String) {
        soap.cancel()                  // stops every request of this engine
        soap.actionNamespaceSlash = true
        soap.setParam(text, forKey: "name")

        soap.didComplete { @Sendable (r: SOAPEngine.Dictionary?, _) in
            print(r ?? [:])
        }

        soap.requestURL("https://example.com/service.asmx",
                        soapAction: "http://example.com/SayHello")
    }
}
```

- A cancelled request calls **neither** `didComplete` nor `didFailed`, unless one was already being delivered on another thread.
- A cancelled `syncRequestURL` throws `NSURLErrorCancelled`.
- The engine can be used again.
- `requestURL` does not cancel earlier requests.

Cancel does not undo anything on the server: an operation that was received is executed.

---

**Next:** [Progress and timeouts](Progress-and-Timeouts)
