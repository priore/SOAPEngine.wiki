A tour of what SOAPEngine does, with one or two lines for each feature. Each title leads to the full page.

## Send any data

```swift
import SOAPEngine

struct Product {
    let name: String
    let tags: [String]
}

func prepareProduct() {
    let soap = SOAPEngine()
    soap.setParam(Product(name: "Lamp", tags: ["home", "light"]), forKey: "product") // your types
    soap.setParam([1, 2, 3], forKey: "ids", subKeyName: "id")                         // lists
    soap.setParam("Genesis", forKey: "book",
                  attributes: ["order": "asc"])     // XML attributes
}
```

[Types](Data-Types) · [Lists and dictionaries](Sending-Arrays-and-Dictionaries) · [Your objects](Sending-Custom-Objects) · [Attributes](XML-Attributes) · [Dates and nil](Dates-and-Empty-Values) · [SOAP header](Custom-Header-and-Envelope)

## Read replies the way you like

- As a [dictionary](Reading-the-Response).
- As [your own `Decodable` types](Decoding-into-Swift-Types).
- As [JSON or data](Getting-JSON-or-Data).
- Only the part chosen with [XPath](Selecting-Data-with-XPath).
- JSON or XML hidden inside a text result is read for you.
- [Faults and errors](Handling-Errors) arrive with the message of the server.

## Files

```swift
import Foundation
import SOAPEngine

func prepareAttachment(photo: Data) {
    let soap = SOAPEngine()
    soap.enableMTOM = true
    let attachment = SOAPEngine.MIME(data: photo)   // the type is guessed
    soap.setParam(attachment, forKey: "photo")      // travels as it is, not as text
}
```

[Files](Sending-and-Receiving-Files) · [Images](Sending-and-Receiving-Images) · [MTOM, send and receive](MTOM-Attachments)

## Call your way

[Closures](Using-Closures), [delegate](Using-the-Delegate), [notifications](Using-Notifications), [synchronous](Synchronous-Requests) or [`await`](Using-SOAPEngine-with-SwiftUI-and-Async-Await). Several requests at once and [cancel](Multiple-Requests-and-Cancel), [progress and timeouts](Progress-and-Timeouts), [changing requests and queues](Advanced-Request-Control). From [Objective-C](Using-SOAPEngine-from-Objective-C) too.

## Many kinds of services

[SOAP 1.1 and 1.2](SOAP-Versions), [ASMX](ASMX-Services), [WCF](WCF-Services), a [WSDL address](Calling-a-WSDL-URL), and [plain XML (REST)](REST-Mode).

## Logins and security

[Basic and Digest](Basic-and-Digest), [NTLM](NTLM), [WS-Security user name](WS-Security-Username), [tokens](Tokens-and-Custom-Headers), [client certificates and pinning](Client-Certificates-and-Pinning), [XML signature and encryption](XML-Signature-and-Encryption), [signature confirmation](Signature-Confirmation), [AES256 values](AES256-Values) and [limits against hostile servers](Limits-for-Untrusted-Services).

Check what has been [tried and what has limits](Known-Limitations).

---

**Next:** [What is SOAP](What-Is-SOAP)
