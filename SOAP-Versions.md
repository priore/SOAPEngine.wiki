SOAP has two versions in use, **1.1** and **1.2**. Your service speaks one of them, or both.

## Set the version

```swift
import SOAPEngine

func useSOAP12() {
    let soap = SOAPEngine()
    soap.version = .version_1_2
    soap.actionNamespaceSlash = true
    soap.requestURL("https://example.com/service.asmx", soapAction: "http://example.com/GetBook")
}
```

| `version` | Use it for |
|-----------|-----------|
| `.version_1_1` (default) | SOAP 1.1 |
| `.version_1_2` | SOAP 1.2 |
| `.version_wcf_1_1` | SOAP 1.1 with [WCF](WCF-Services) actions that contain the contract name |
| `.rest` | [XML over HTTP, without SOAP](REST-Mode) |

## How do I know?

In the [WSDL](Reading-a-WSDL), the namespace `http://schemas.xmlsoap.org/wsdl/soap/` marks a SOAP 1.1 binding, and `http://schemas.xmlsoap.org/wsdl/soap12/` a SOAP 1.2 one.

## What changes

| | 1.1 | 1.2 |
|--|-----|-----|
| Envelope namespace | `http://schemas.xmlsoap.org/soap/envelope/` | `http://www.w3.org/2003/05/soap-envelope` |
| Action | `SOAPAction` header | inside `Content-Type`: `text/xml; charset=utf-8; action="…"` |

- The library sends SOAP 1.2 with the content type `text/xml`.
- A server that insists on `application/soap+xml` refuses it: change the header with [`didBeforeSendingURLRequest`](Advanced-Request-Control).
- SOAP 1.2 with MTOM was checked against WCF.
- XML signature was checked with SOAP 1.1 only.

---

**Next:** [ASMX services](ASMX-Services)
