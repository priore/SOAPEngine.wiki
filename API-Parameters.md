The values of a request. They are written in the order of the calls and used by the next request only. What each Swift type becomes is in [Data types](Data-Types).

## Functions

```text
setParam(_ value: Any?, forKey key: String? = nil, attributes: SOAPEngine.Attributes? = nil) -> Self
setParam(_ value: Any?, forKey key: String? = nil, subKeyName: String? = nil, attributes: SOAPEngine.Attributes? = nil) -> Self
clearValues() -> Self
mimePart(id: String) -> MIME?
```

| Function | Description |
|----------|-------------|
| `setParam(_:forKey:attributes:)` | Adds a value with its XML tag and attributes. `nil` adds nothing, unless `replaceNillable` is on |
| `setParam(_:forKey:subKeyName:attributes:)` | The same, with a tag for each item of a collection |
| `clearValues()` | Removes the parameters prepared so far |
| `mimePart(id:)` | A MIME part of the latest reply, by Content-ID. The whole id must match, with or without `<` and `>`; case and accents are ignored |

| Argument | Description | Example value |
|----------|-------------|---------------|
| `value` | A simple value, array, set, dictionary, object, struct, enum, image or `MIME` | `"Anna"`, `10`, `["a", "b"]` |
| `key` | XML tag | `"name"` |
| `subKeyName` | XML tag of the items | `"name"` |
| `attributes` | Attributes of the tag | `["currency": "EUR"]` |

## Example

```swift
import SOAPEngine

func prepare() {
    let soap = SOAPEngine()
    soap.setParam("Anna", forKey: "name")
        .setParam(["Anna", "Bob"], forKey: "friends", subKeyName: "friend")
        .setParam(10, forKey: "price", attributes: ["currency": "EUR"])
}
```

## A value with attributes inside a collection

`SOAPEngine.ValueAttributes` gives attributes to one item of a dictionary or array.

| Member | Type | Description | Example value |
|--------|------|-------------|---------------|
| `init(value:attributes:)` | initializer | Creates the pair | |
| `value` | `Any?` | Content of the tag | `10` |
| `attributes` | `[String: String]?` | Attributes of the tag | `["currency": "EUR"]` |

## Type aliases

| Alias | Type | Example value |
|-------|------|---------------|
| `SOAPEngine.Array` | `[Any]` | `["a", "b"]` |
| `SOAPEngine.Attributes` | `[String: String]` | `["currency": "EUR"]` |
| `SOAPEngine.Dictionary` | `[String: Any]` | `["name": "Anna", "age": 30]` |

---

**Next:** [Requests](API-Requests)
