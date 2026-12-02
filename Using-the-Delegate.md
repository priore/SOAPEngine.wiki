A **delegate** is an object that receives the events of the engine through its methods. Use it when one object handles many requests.

## Example

```swift
import Foundation
import SOAPEngine

final class BookLoader: NSObject, SOAPEngineProtocol {
    private let soap = SOAPEngine()

    func load() {
        soap.delegate = self
        soap.actionNamespaceSlash = true
        soap.requestURL("https://example.com/service.asmx",
                        soapAction: "http://example.com/GetBook")
    }

    // nonisolated: the library calls these methods on a background thread
    nonisolated func soapEngine(_ soapEngine: SOAPEngine,
                                didCompletedWithDictionary dictionary: SOAPEngine.Dictionary?,
                                _ statusCode: Int) {
        print("reply", dictionary ?? [:])
    }

    nonisolated func soapEngine(_ soapEngine: SOAPEngine,
                                didFailed statusCode: Int,
                                _ error: Error?) {
        print("error", statusCode, error?.localizedDescription ?? "")
    }
}
```

The class must be a subclass of `NSObject`. Keep your object in a property: the engine holds its delegate **weakly**.

## Methods

All are optional. Each starts with `soapEngine(_:`.

| Label | When |
|-------|------|
| `didBeforeSendingURLRequest:` → `URLRequest?` | before sending |
| `didSendDataSize:_:` , `didSendedProgress:` | while sending |
| `didReceiveResponse:_:` → `Bool` | the server answers; `false` stops |
| `didReceiveDataSize:_:` , `didReceivedProgress:` | while receiving |
| `didBeforeParsingResponseData:` → `Data?` | raw reply |
| `didMimeParts:` | MTOM attachments |
| `didCompleted:` | end, status only |
| `didCompletedWithData:_:` | end, result as JSON bytes |
| `didCompletedWithDictionary:_:` | end, result as dictionary |
| `didFailed:_:` | error |

## Warning: spelling

Because the methods are optional, a wrong name or label **is not an error**: the method is simply never called. Let Xcode complete the name for you.

## With closures too

Closures, delegate and notifications are all called. One exception: if you set the closure `didResponseCode`, the delegate is not asked whether to continue.

---

**Next:** [Notifications](Using-Notifications)
