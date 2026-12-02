A SOAP message is text, so a file must be turned into text or attached to the message. There are two ways.

| Way | How it travels | Use it when |
|-----|----------------|-------------|
| **Base64** (default) | the file is written as text inside the XML, about one third bigger | small files, any service |
| **MTOM** | the file travels as a separate part, as it is | large files, **only if the service supports MTOM** |

For MTOM see [MTOM: what it is](MTOM-Attachments). This page shows Base64.

## Send a file

Pass its content as `Data`:

```swift
import Foundation
import SOAPEngine

func upload(file: URL) throws {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.setParam(file.lastPathComponent, forKey: "fileName")
    soap.setParam(try Data(contentsOf: file), forKey: "content")  // sent as Base64

    soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, status) in
        print("sent", result ?? [:])
    }

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/Upload")
}
```

## Receive a file

The Base64 text arrives as a `String`: decode it and save it.

```swift
import Foundation
import SOAPEngine

func download(to folder: URL) {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true

    soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, status) in
        guard let name = result?["FileName"] as? String,
              let text = result?["Content"] as? String,
              let data = Data(base64Encoded: text, options: .ignoreUnknownCharacters) else {
            print("no file in the reply")
            return
        }
        // the name comes from the server: keep only its last part, and refuse special names
        let safeName = (name as NSString).lastPathComponent
        guard !["", ".", "..", "/"].contains(safeName) else {
            print("unusable file name")
            return
        }
        let destination = folder.appendingPathComponent(safeName)
        do {
            // fails if the file exists already: nothing is overwritten
            try data.write(to: destination, options: .withoutOverwriting)
        } catch {
            print(error.localizedDescription)
        }
    }

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetFile")
}
```

`FileName` and `Content` are the names used by the example service: use those of yours.

## Good to know

- The whole file is held in memory, both ways.
- Bytes of `Data` in a list are named `base64Binary`: see [Arrays](Sending-Arrays-and-Dictionaries).
- Progress: see [Upload with a progress bar](Recipe-Upload-with-Progress).

---

**Next:** [Images](Sending-and-Receiving-Images)
