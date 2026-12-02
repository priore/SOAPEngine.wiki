MTOM works with both SOAP versions. The settings depend on how the service is published.

## Choose the version

| The service uses | Set |
|------------------|-----|
| SOAP 1.1 (WCF: `basicHttpBinding` with MTOM encoding) | nothing: `version_1_1` is the default |
| SOAP 1.2 with WS-Addressing (WCF: custom binding with MTOM) | `soap.version = .version_1_2` |

```swift
import Foundation
import SOAPEngine

func sendWithSOAP12(file: Data) {
    let soap = SOAPEngine()
    soap.version = .version_1_2                // SOAP 1.2 and WS-Addressing
    soap.actionNamespaceSlash = true
    soap.enableMTOM = true
    soap.setParam(SOAPEngine.MIME(data: file), forKey: "data")

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.svc",
                    soapAction: "http://example.com/Upload")
}
```

With SOAP 1.2 and MTOM the library adds the `wsa:Action` and `wsa:To` headers of WS-Addressing.

## `version_wcf_1_1` or `version_1_1`?

- `enableMTOM` does not change the namespace of the operation.
- Look at the SOAPAction in the WSDL:

| SOAPAction | Namespace | Version |
|------------|-----------|---------|
| `http://tempuri.org/Upload` | `http://tempuri.org/` | `.version_1_1` |
| `http://tempuri.org/IFiles/Upload` | `http://tempuri.org/` | `.version_wcf_1_1` |

Both need `actionNamespaceSlash = true` here, because the namespace ends with `/`.

## Limits

- The reply keeps its attributes: values are pairs `value` and `attributes`.
- MTOM and [XML signature](XML-Signature-and-Encryption) cannot be used together.
- Messages are held in memory. For services that you do not trust, set [limits](Limits-for-Untrusted-Services).

---

**Next:** [Closures](Using-Closures)
