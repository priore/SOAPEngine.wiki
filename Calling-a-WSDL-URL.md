You can give the address of the **WSDL** and the name of the operation: the library reads the WSDL, finds the address of the service and the SOAPAction, and makes the call.

## Example

```swift
import SOAPEngine

func callByOperationName() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.setParam("Anna", forKey: "name")

    soap.didComplete { @Sendable (r: SOAPEngine.Dictionary?, _) in
        print(r ?? [:])
    }

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.asmx?wsdl",
                    soapAction: "SayHello")
}
```

## The two conditions

1. The address ends with `?wsdl`, **in lowercase**.
2. `soapAction` is only the operation name. If it starts with `http://` or `https://`, `?wsdl` is removed and the operation is called directly.

## Cost

- Every call downloads and reads the WSDL first: two requests instead of one, and a WSDL can be large.
- For an app, read the values once ([Reading a WSDL](Reading-a-WSDL)) and write them in your code.

## Limits

- Only the first file is read: definitions in other files (`wsdl:import`) are not followed.
- The address written in the WSDL is the one that is called. Use this only with a WSDL that you trust, over `https`: the parameters and the login go to that address.
- If the operation is not found: *"Invalid WSDL format, the location attribute and soapAction attribute not found!"*

---

**Next:** [REST mode](REST-Mode)
