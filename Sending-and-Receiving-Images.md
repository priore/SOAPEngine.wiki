An image travels as the bytes of an image file, written as Base64 text.

## Pass the image object

When you pass a `UIImage` (or a `UIImageView`) or, on the Mac, an `NSImage`, the library sends it as a **PNG** file.

- Version 1.x sent the raw pixels, which a server cannot open.
- An image that cannot be converted, for example an empty one, stops the request with an error.

## Choose the format yourself (UIKit platforms)

PNG keeps every pixel but is large for photos. To send a JPEG, pass its `Data`:

```swift
import UIKit
import SOAPEngine

func send(photo: UIImage) {
    // choose the format: JPEG is smaller, PNG keeps every pixel
    guard let jpeg = photo.jpegData(compressionQuality: 0.8) else { return }

    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.setParam(jpeg, forKey: "content")

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/Upload")
}
```

## Receive an image

```swift
import UIKit
import SOAPEngine

func loadPhoto(show: @escaping @MainActor @Sendable (UIImage) -> Void) {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true

    soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, status) in
        guard let text = result?["Content"] as? String,
              let data = Data(base64Encoded: text,
                              options: .ignoreUnknownCharacters) else { return }
        Task { @MainActor in
            if let image = UIImage(data: data) { show(image) }
        }
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetFile")
}
```

On the Mac, to keep the original file read it with `Data(contentsOf:)`, and create an image from a reply with `NSImage(data:)`.

For large pictures, if the service supports it, use [MTOM](MTOM-Attachments).

---

**Next:** [MTOM: what it is](MTOM-Attachments)
