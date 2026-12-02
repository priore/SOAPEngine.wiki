Some services want extra data in the **SOAP header**, for example an access key. The SOAP header is a part of the XML message: it is not an HTTP header.

## A custom header

Two settings are needed. With `header` alone, **nothing is sent**.

```swift
import SOAPEngine

func callWithHeader() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.authorization.type = .custom                 // required
    soap.header = ["AuthHeader": ["Key": "my-key", "User": "my-username"]]
    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/Save")
}
```

```xml
<soap:Header>
  <AuthHeader>
    <Key>my-key</Key>
    <User>my-username</User>
  </AuthHeader>
</soap:Header>
```

Keys are sent in alphabetical order. When you need namespaces, another order or attributes, give the XML as text. It is sent **as it is**, so escape the values that you put in it:

```swift
import SOAPEngine

func prepareTextHeader() {
    let soap = SOAPEngine()
    soap.authorization.type = .custom
    soap.header = "<Key xmlns=\"http://example.com/\">my-key</Key>"
}
```

## The envelope

- `soap.envelope` adds namespace declarations to the outer element, as a dictionary or as text: `soap.envelope = ["xmlns:ex": "http://example.com/extra"]`. You can then use the prefix in a name: `soap.setParam(1, forKey: "ex:a")`.
- `soap.soapNamespace` changes the prefix of the SOAP elements (default `soap`): with `"s"` you get `<s:Envelope>`.

## Good to know

- `.custom` is an authorization type: it cannot be combined with another one.
- For an **HTTP** header, such as an API key, see [Tokens and custom headers](Tokens-and-Custom-Headers).
- Check the result with [See the request and the reply](Inspecting-Requests-and-Replies).

---

**Next:** [Control the XML](Controlling-the-XML)
