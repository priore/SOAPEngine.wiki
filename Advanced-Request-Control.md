These tools let you step into a request: change it before it leaves, look at the answer, choose where the work is done.

## Change the request before it is sent

```swift
import Foundation
import SOAPEngine

func addHTTPHeader() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true

    soap.didBeforeSendingURLRequest { @Sendable request in
        var changed = request
        changed?.setValue("my-key", forHTTPHeaderField: "X-API-Key")
        return changed                 // this request is sent
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetBook")
}
```

## Stop when the server starts to answer

```swift
import SOAPEngine

func acceptOnlySuccess() {
    let soap = SOAPEngine()

    soap.didResponseCode { @Sendable response, status in
        status < 500        // false stops: didFailed gets the HTTP status and an error with code -999 (cancelled)
    }
}
```

Returning `false` for status 500 also hides the message of a SOAP fault.

## The raw reply

`didBeforeParsingResponseData` receives the bytes of the reply and returns the bytes to read.

- You can log them or repair them.
- If it returns `nil`, nothing is read and `didComplete` receives `nil`.

```swift
import Foundation
import SOAPEngine

func logRawReply() {
    let soap = SOAPEngine()

    soap.didBeforeParsingResponseData { @Sendable data in
        print(String(data: data ?? Data(), encoding: .utf8) ?? "")
        return data
    }
}
```

For signed requests these bytes are **not yet verified**: do not trust them.

## Other settings

| Setting | Meaning | Default |
|---------|---------|---------|
| `userAgent` | the `User-Agent` header | `SOAPEngine` |
| `cachePolicy` | `URLRequest` cache policy | ignore the local cache |
| `requestQueue` | queue of the network events | a queue of the engine (not the main one) |
| `parsingQueue` | queue that reads the reply and calls `didComplete` | a background queue |
| `SOAPEngine.share` | one engine shared by the whole app: its parameters and settings too, so tasks or threads that call services together need an engine each | |

Prefer your own engines to `share`: its settings are visible to everyone who uses it.

---

**Next:** [SOAP 1.1 and 1.2](SOAP-Versions)
