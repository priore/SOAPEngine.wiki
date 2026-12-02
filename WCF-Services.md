**WCF** is a Microsoft technology for services. Their addresses often end with `.svc`.

## Which bindings work

A **binding** is how a WCF service communicates. Checked with the library:

- `basicHttpBinding` style services (SOAP 1.1)
- MTOM with SOAP 1.1 and 1.2
- WS-Security user name with the password in clear over a transport binding
- NTLM
- message signature and encryption in the format of [XML signature and encryption](XML-Signature-and-Encryption)

Other bindings, such as `wsHttpBinding` with its default message security, or `netTcpBinding`, are not supported.

## Example

In WCF the SOAPAction usually contains the contract name: `http://tempuri.org/IBookService/GetBook`. Set `version_wcf_1_1`, so that the library removes both the operation and the contract to get the namespace.

```swift
import SOAPEngine

func callWCF() {
    let soap = SOAPEngine()
    soap.version = .version_wcf_1_1
    soap.actionNamespaceSlash = true      // namespace http://tempuri.org/

    soap.didComplete { @Sendable (r: SOAPEngine.Dictionary?, _) in
        print(r ?? [:])
    }

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/BookService.svc",
                    soapAction: "http://tempuri.org/IBookService/GetBook")
}
```

If the SOAPAction has no contract name (`http://tempuri.org/GetBook`), keep `version_1_1`: with `version_wcf_1_1` the namespace would be cut to `http:/` (with `actionNamespaceSlash` on).

## Parameter order

WCF can ignore a value that arrives in the wrong order. Add parameters in the order of the WSDL.

For objects, WCF data contracts usually expect alphabetical order unless the service says otherwise:

- a [struct](Sending-Custom-Objects) sends its properties in the order of declaration
- a dictionary sends them in ascending character order (capital letters before lowercase)

## Errors

A WCF fault arrives in `didFailed`, with the text written by the server, in the language of the server.

---

**Next:** [Call through the WSDL address](Calling-a-WSDL-URL)
