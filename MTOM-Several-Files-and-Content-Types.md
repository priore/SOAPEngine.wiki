You can attach more than one file to a request, and describe each one.

## Two files

```swift
import Foundation
import SOAPEngine

func sendTwoFiles(photo: Data, manual: Data) {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.enableMTOM = true

    let first = SOAPEngine.MIME(data: photo)
    first.type = "image/jpeg"
    first.disposition = "attachment; filename=\"photo.jpg\""

    let second = SOAPEngine.MIME(data: manual)
    second.type = "application/pdf"
    second.disposition = "attachment; filename=\"manual.pdf\""

    soap.setParam("Lamp", forKey: "name")     // an ordinary parameter
    soap.setParam(first, forKey: "photo")
    soap.setParam(second, forKey: "manual")

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.svc",
                    soapAction: "http://example.com/SaveProduct")
}
```

## Content types

- `SOAPEngine.MIME(data:)` guesses the type from the signature at the start of the data (PNG, JPEG, PDF, ZIP and other common formats).
- A content that matches none gets `application/octet-stream`.
- A guess is not a check of the content: a text that begins with `BM` is taken for an image.
- **Set `type` yourself** whenever the service cares about it.

## Properties you can set

| Property | Default | Example |
|----------|---------|---------|
| `type` | guessed | `"audio/aac"` |
| `disposition` | none | `"attachment; filename=\"a.pdf\""` |
| `encoding` | `binary` | leave it |
| `id` | a unique text | leave it |

- Use a plain file name in `disposition`.
- These headers are written exactly as you give them, so never put in them text that you do not control.

---

**Next:** [MTOM: SOAP versions and WCF](MTOM-with-SOAP-Versions-and-WCF)
