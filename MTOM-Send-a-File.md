Here you send one file as an MTOM attachment. Read [MTOM: what it is](MTOM-Attachments) first.

## Example

```swift
import Foundation
import SOAPEngine

func sendWithMTOM(file: URL) throws {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.enableMTOM = true                       // 1. turn MTOM on

    let attachment = SOAPEngine.MIME(data: try Data(contentsOf: file))
    attachment.type = "application/pdf"          // 2. say what the file is

    soap.setParam(attachment, forKey: "data")    // 3. add it like any parameter

    soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, status) in
        print(result ?? [:])
    }

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.svc",
                    soapAction: "http://example.com/Upload")
}
```

- The name in `forKey` is the name of the parameter that holds the file, as the WSDL shows it.
- You can add ordinary parameters in the same request.

## The reply

With MTOM on, the reply keeps its attributes, so **every value is a pair** `value` and `attributes`. For a service that returns one text:

```text
["Body": ["Sha256Response": ["Sha256Result": ["attributes": [:], "value": "69dbee89…"],
                             "attributes": [:]],
          "attributes": [:]]]
```

Read it with `result?.keyPath("Body.Sha256Response.Sha256Result.value") as? String`, using the names of your service.

## Common errors

| What you see | Cause |
|--------------|-------|
| `The reply is a MIME message: set enableMTOM to read it!` | `enableMTOM` is off and the service answers with MTOM |
| `A MIME attachment requires enableMTOM with a SOAP version…` | `enableMTOM` was not set, or `version` is `.rest` |
| the service cannot read the message, with a namespace cut to `http:/` in its error | `version_wcf_1_1` used with a SOAPAction without contract name: see [MTOM: SOAP versions and WCF](MTOM-with-SOAP-Versions-and-WCF) |

---

**Next:** [MTOM: receive files](MTOM-Receive-Files)
