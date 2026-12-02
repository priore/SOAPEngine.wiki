**XPath** is a way to point to a part of an XML document. With `xPath` you choose which part of the reply becomes your result.

## Example

```swift
import SOAPEngine

func readOnlyTheHeader() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.xPath = "//*[local-name()='Session']"   // the element named Session, wherever it is

    soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, status) in
        print(result?["Session"] as? String ?? "")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetDetails")
}
```

## Useful expressions

| `xPath` | Result |
|---------|--------|
| `/*/*/*/*/*` (default) | the elements inside the result of the operation |
| `/*/*` | the whole message: `Header` and `Body` |
| `//*[local-name()='Book']` | every `Book`, wherever it is |
| `//*[local-name()='Title']` | every `Title`: `["Title": ["First", "Second"]]` |

With `/*/*` a reply with a header looks like this:

```text
["Header": ["Session": "abc123"],
 "Body": ["GetDetailsResponse": ["GetDetailsResult": ["Book": [...]]]]]
```

Use `local-name()='…'`: it matches the name of an element whatever its namespace prefix is.

## When nothing matches

- First, if the result of the operation is a text that holds [JSON or XML](Getting-JSON-or-Data), you get that content.
- Otherwise you get the whole body instead of an empty result.
- If your result looks bigger than expected, check the spelling of the expression.

In REST mode `xPath` is set to `.` (the whole document) when you set `version = .rest`.

---

**Next:** [JSON text and raw data](Getting-JSON-or-Data)
