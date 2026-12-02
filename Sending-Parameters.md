A **parameter** is a value that the operation needs, for example a name or a quantity. You add each one with `setParam`, giving its value and the name that the service expects.

## Example

```swift
import SOAPEngine

func saveProduct() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true

    soap.setParam("Lamp", forKey: "name")      // text
    soap.setParam(3, forKey: "quantity")       // whole number
    soap.setParam(19.9, forKey: "price")       // decimal number
    soap.setParam(true, forKey: "available")   // yes or no

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/Save")
}
```

## What is sent

```xml
<Save xmlns="http://example.com/">
  <name>Lamp</name>
  <quantity>3</quantity>
  <price>19.9</price>
  <available>true</available>
</Save>
```

## Rules

- **Names** must be those of the service, capital letters included.
- **Order:** parameters are sent in the order in which you add them. Some services, WCF in particular, expect a precise order.
- **Special characters** (`<`, `>`, `&`) are escaped for you: `"a < b"` is sent as `a &lt; b`.
  - Only a complete [CDATA block](Controlling-the-XML) is left as it is; the server still reads its content as text.
  - XML that **you** write as a [header](Custom-Header-and-Envelope) or envelope text is not escaped.
- Calls can be chained: `soap.setParam(1, forKey: "a").setParam(2, forKey: "b")`.
- A request takes the parameters with it. To throw away parameters that you prepared and did not send, call `clearValues()`.

## Common errors

| What you see | Cause |
|--------------|-------|
| `"bad name" is not a valid XML name: the request was not sent!` | a name contains a space, or begins with a digit |
| the service says that a value is missing | the name or the order is not the expected one |

---

**Next:** [Which types can I send](Data-Types)
