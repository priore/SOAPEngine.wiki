When a service answers with MTOM, each file is a **part** of the reply. The closure `didMimeParts` gives you all the parts, with their bytes.

## Save every file

```swift
import Foundation
import SOAPEngine

func receiveWithMTOM(into folder: URL) {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.enableMTOM = true

    soap.didMimeParts { @Sendable parts in
        // the first part is the XML of the message itself: skip it
        for (index, part) in parts.enumerated() where !part.type.contains("xop+xml") {
            let destination = folder.appendingPathComponent("attachment-\(index)")
            do {
                try part.data.write(to: destination)
                print("saved", part.type, part.data.count, "bytes")
            } catch {
                print(error.localizedDescription)
            }
        }
    }

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.svc",
                    soapAction: "http://example.com/GetAttachments")
}
```

`didMimeParts` is called before `didComplete`.

## What a part holds

| Property | Meaning |
|----------|---------|
| `id` | the `Content-ID`, usually between `<` and `>` |
| `type` | the content type, for example `image/png` |
| `data` | the bytes of the file |
| `disposition` | the `Content-Disposition` header, if sent |
| `encoding` | the `Content-Transfer-Encoding` |

## Which file is which?

The XML says where each file belongs: an `Include` element points to a part.

The library replaces each `Include`, at any depth, with the **description** of its part. With two fields, `Photo` and `Manual`, the result looks like this (shortened):

```text
["Photo":  ["Include": ["value": ["id": "<photo1>",  "type": "image/png",       "encoding": "binary", …], "attributes": [:]], "attributes": [:]],
 "Manual": ["Include": ["value": ["id": "<manual1>", "type": "application/pdf", "encoding": "binary", …], "attributes": [:]], "attributes": [:]]]
```

The bytes are not in the dictionary: take them from the part with that `id`. This function finds it:

```swift
import Foundation
import SOAPEngine

/// The part that a field of the result points to, for example the field "Photo".
nonisolated func attachment(of field: Any?, in parts: [SOAPEngine.MIME]) -> SOAPEngine.MIME? {
    guard let include = (field as? [String: Any])?["Include"] as? [String: Any],
          let id = (include["value"] as? [String: Any])?["id"] as? String else { return nil }
    return parts.first { $0.id == id }
}
```

- In `didComplete`, take the parts from `didMimeParts`, or from `soap.mimeParts` if only one request is running.
- If no part has the `Content-ID` of an `Include`, that `Include` stays as the server wrote it, with its `href`, and the function gives `nil`.

## When the result is the file itself

If the operation returns just the bytes, the `Include` element **is** the result: the dictionary starts with `"Include"`, with the same description inside.

---

**Next:** [MTOM: several files and content types](MTOM-Several-Files-and-Content-Types)
