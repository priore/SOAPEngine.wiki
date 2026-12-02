**Notifications** are messages that any part of your app can listen to, through `NotificationCenter`. The engine posts them for every request.

## Example

```swift
import Foundation
import SOAPEngine

func observe(_ soap: SOAPEngine) -> NSObjectProtocol {
    NotificationCenter.default.addObserver(forName: SOAPEngine.Nofitication.didFinishLoading,
                                           object: soap, queue: .main) { note in
        let status = note.userInfo?[SOAPEngine.Nofitication.Key.statusCode] as? Int
        print("finished", status ?? 0)
    }
}
```

The name is spelled `Nofitication` in the library: keep this spelling.

Keep the returned value, and pass it to `NotificationCenter.default.removeObserver` when you no longer need it.

## The notifications

| Name (`SOAPEngine.Nofitication.…`) | Keys in `userInfo` (`…Key.…`) |
|------------------------------------|-------------------------------|
| `didBeforeSendingURLRequest` | `request` |
| `didSendDataSize` | `size`, `totalSize` |
| `didReceiveResponseCode` | `statusCode`, `response` |
| `didReceiveDataSize` | `size` and `data` of the new piece, `totalSize` (0 if unknown) |
| `didBeforeParsingResponseData` | `statusCode`, `data` |
| `didMimeParts` | `mime` |
| `didFinishLoading` | `statusCode`, `dictionary`, `data` |
| `didFailWithError` | `statusCode`, `error` |

They arrive in this order. With `queue: nil` the observer runs on a background thread.

In `didBeforeSendingURLRequest` the value of `request` is an `NSMutableURLRequest`: what you change in it is sent.

---

**Next:** [Synchronous requests](Synchronous-Requests)
