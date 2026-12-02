Most services work with the default settings. Use these only when a service asks for a special form of XML.

| Setting | What it does |
|---------|--------------|
| `actionNamespaceSlash` | adds `/` at the end of the namespace of the operation (not when the SOAPAction contains `#`) |
| `xsdDataTypes` | adds `xsi:type` to values: see [Which types can I send](Data-Types) |
| `escapingHTML` | also escapes quotes `"` and `'` in values |
| `defaultTagName` | name of a value without a name (default `input`) |
| `soapNamespace` | prefix of the SOAP elements (default `soap`) |
| `encoding` | text encoding of the message (default UTF-8) |
| `actionQuotes` | always puts the `SOAPAction` header between quotes |
| `soapActionRequest` | sends this `SOAPAction` header instead of the one of the request |

**Set before `setParam`** every setting that changes how parameters are written:

- `xsdDataTypes`
- `escapingHTML`
- `defaultTagName`
- `dateFormat`
- `replaceNillable`
- `prefixObjectName`
- `replacePrefixObjectName`
- `encryptionPassword`
- `encryptionMode`

With a password set too late the request is [not sent](AES256-Values).

## CDATA

A **CDATA** block is a piece of text that XML does not interpret, often used to send HTML. The library keeps it as it is:

```swift
import SOAPEngine

func prepareCDATA() {
    let soap = SOAPEngine()
    soap.setParam("<![CDATA[<b>bold</b>]]>", forKey: "html")
}
```

```xml
<html><![CDATA[<b>bold</b>]]></html>
```

## Encoding

```swift
import SOAPEngine

func prepareLatin1() {
    let soap = SOAPEngine()
    soap.encoding = .isoLatin1   // declared in the message and in the Content-Type header
}
```

If a value cannot be written in that encoding, the request is not sent and you get an error. Keep UTF-8 unless the service requires something else.

---

**Next:** [Dictionaries and single values](Reading-the-Response)
