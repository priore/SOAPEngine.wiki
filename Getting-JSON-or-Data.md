The result can also arrive as **JSON**, as text or as bytes: useful to save it, to log it, or to pass it to code that reads JSON.

## JSON text

```swift
import SOAPEngine

func loadAsJSON() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true

    soap.didComplete { @Sendable (json: String?, status) in
        print(json ?? "")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetBooks")
}
```

```text
{"Book":[{"Pages":"100","Title":"First"},{"Title":"Second","Pages":"200"}]}
```

## JSON bytes

Declare `Data?` in the closure. You can give it to your own `JSONDecoder`:

```swift
import Foundation
import SOAPEngine

func loadAsData() {
    let soap = SOAPEngine()

    soap.didComplete { @Sendable (data: Data?, status) in
        let object = data.flatMap { try? JSONSerialization.jsonObject(with: $0) }
        print(object ?? "no data")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetBooks")
}
```

This is the **JSON of the result**, not the XML received. For the XML, see [See the request and the reply](Inspecting-Requests-and-Replies).

## A result that contains JSON or XML as text

Some services return one text that is itself a JSON document, or an XML document that starts with `<?xml`. The library reads it for you. For the reply text `{"name":"Anna","roles":["admin"]}` you get:

```text
["name": "Anna", "roles": ["admin"]]
```

- A JSON list arrives under the key `array`.
- A text that only looks like JSON stays a text.

To keep the original text instead, point `xPath` to the result element:

```swift
import SOAPEngine

func keepTheText() {
    let soap = SOAPEngine()
    soap.xPath = "//*[local-name()='GetJsonResult']"
    // result?["GetJsonResult"] is the text as the service sent it
}
```

---

**Next:** [Errors and SOAP faults](Handling-Errors)
