For large messages you can show how much has been sent and received, and decide how long to wait.

## Progress

```swift
import Foundation
import SOAPEngine

func downloadWithProgress() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true

    soap.didSendedProgress { @Sendable progress in
        print("sent", Int(progress.fractionCompleted * 100), "%")
    }

    soap.didReceivedProgress { @Sendable progress in
        if progress.totalUnitCount > 0 {
            print("received", Int(progress.fractionCompleted * 100), "%")
        } else {
            print("received", progress.completedUnitCount, "bytes, total unknown")
        }
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetFile")
}
```

- The total is known only when the server sends the `Content-Length` header.
- `didReceiveDataSize` gives two numbers:
  - received so far
  - the total expected (`-1` if unknown; the [notification](Using-Notifications) gives 0 instead)
- `didSendDataSize` gives two numbers too:
  - sent so far
  - the total to send
  - `didSendedProgress` gives the same as a `Progress`
- With `soap.cancel()` inside a progress closure you can stop a reply that is too large. See also [limits](Limits-for-Untrusted-Services).

## Timeout

```swift
import SOAPEngine

func prepareTimeout() {
    let soap = SOAPEngine()
    soap.requestTimeout = 20      // seconds; the default is 60
}
```

- It is the time without any data after which the system gives up, not the longest duration of the whole request.
- When it expires, `didFailed` receives an error with code `NSURLErrorTimedOut`:
  - its status is -1 if no reply had started, otherwise the HTTP status
  - see [Errors](Handling-Errors)
- The library does not retry a request that timed out.
- The server may have received it: repeat it only if the operation is safe to run twice.

---

**Next:** [Change the request, queues and cache](Advanced-Request-Control)
