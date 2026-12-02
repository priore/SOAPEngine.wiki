A **WSDL** is the document in which a service describes itself. Here you learn where it is and how to take from it the values for a request. You read it with your browser.

## Open it

Add `?wsdl` to the address of the service:

```text
https://example.com/service.asmx?wsdl
```

For WCF services the address usually ends with `.svc?wsdl`.

## Find the values

The prefixes before the colon (`wsdl:`, `soap:`, `s:`) change from service to service: search for the word after the colon.

**1. The address of the service:** search for `address location`.

```xml
<soap:address location="https://example.com/service.asmx" />
```

**2. The SOAPAction:** search for `soapAction`, next to the name of your operation.

```xml
<wsdl:operation name="SayHello">
  <soap:operation soapAction="http://example.com/SayHello" />
```

**3. The namespace:** search for `targetNamespace`.

```xml
<wsdl:definitions targetNamespace="http://example.com/">
```

It ends with `/` here, so set `actionNamespaceSlash = true`. If it does not end with `/`, leave the property as it is (`false`).

**4. The parameters:** search for the element with the name of the operation.

```xml
<s:element name="SayHello">
  <s:complexType>
    <s:sequence>
      <s:element name="name" type="s:string" />
```

Some WSDL files keep these definitions in a second file: look for `schemaLocation` and open that address.

## Use them

```swift
import SOAPEngine

func callSayHello() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true                    // from targetNamespace
    soap.setParam("Anna", forKey: "name")               // from the element
    soap.requestURL("https://example.com/service.asmx", // from address location
                    soapAction: "http://example.com/SayHello")
}
```

This shows only where each value goes: add `didComplete` and `didFailed` before `requestURL`, as in [Your First Request](Your-First-Request).

## Can the library read the WSDL?

Yes:

- Give the address ending with `?wsdl` (lowercase).
- As `soapAction`, give only the name of the operation.
- SOAPEngine downloads the WSDL, finds the address and the SOAPAction, then calls the operation.
- Every call downloads the WSDL again, so prefer to read the values once and write them in your code.
- The namespace still follows `actionNamespaceSlash`.

```swift
import SOAPEngine

func callThroughWSDL() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.setParam("Anna", forKey: "name")

    soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, statusCode) in
        print(result as Any)
    }

    soap.didFailed { @Sendable statusCode, error in
        print(error as Any)
    }

    soap.requestURL("https://example.com/service.asmx?wsdl",
                    soapAction: "SayHello")
}
```

## Special cases

- The SOAPAction contains `#`, as in `urn:example#SayHello`: write it as it is. The part before `#` is the namespace.
- WCF service: set `soap.version = .version_wcf_1_1`.
  - Its SOAPAction ends with the contract and the operation, as in `http://example.com/IService/SayHello`: SOAPEngine removes both to get the namespace.
  - As above, set `actionNamespaceSlash = true` if the namespace ends with `/`.
- The namespace or the name of the operation does not match the SOAPAction:
  - pass as `soapAction` the namespace followed by the operation
  - put the real SOAPAction in `soap.soapActionRequest`

---

**Next:** [Simple parameters](Sending-Parameters)
