**ASMX** is an older Microsoft technology for web services. Their addresses end with `.asmx`.

## Example

Many ASMX services use the namespace `http://tempuri.org/`, which ends with `/`.

```swift
import SOAPEngine

func callASMX() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true          // the namespace ends with "/"
    soap.setParam("Anna", forKey: "name")

    soap.didComplete { @Sendable (r: SOAPEngine.Dictionary?, _) in
        print(r ?? [:])
    }

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://tempuri.org/SayHello")
}
```

## Find the details

- Open the address of the service in a browser: an ASMX service often shows a page with its operations.
- Click one to see a sample request, with the exact namespace, SOAPAction and parameter names.
- The [WSDL](Reading-a-WSDL) is at `…/service.asmx?wsdl`.

## Common problems

| Problem | Try |
|---------|-----|
| the parameters arrive empty | `actionNamespaceSlash`; the exact parameter names |
| *"Server did not recognize the value of HTTP Header SOAPAction"* (a message of ASMX servers) | copy the SOAPAction from the WSDL |

## A reply with nothing inside

If the server answers with an empty envelope and the namespace of the reply differs from the one sent, the library sends the request **once more** with the other form of `actionNamespaceSlash`. Set the property correctly, above all for operations that must not run twice.

---

**Next:** [WCF services](WCF-Services)
