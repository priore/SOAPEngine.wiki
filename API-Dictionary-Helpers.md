Two helpers added to Swift dictionaries.

## `keyPath`

```text
keyPath(_ keyPath: String) -> Any?
keyPath<T>(_ keyPath: String) -> T?
```

Reads a nested value. The keys are separated by dots and their case is ignored. The second form gives `nil` also when the value has another type.

| Argument | Example value |
|----------|---------------|
| `keyPath` | `"user.name"` |

## `SOAPEngine.Dictionary(forKey:value:attributes:)`

```text
init(forKey key: String, value: Any?, attributes: SOAPEngine.Attributes?)
```

A dictionary with one value and the attributes of its tag, to use as a parameter.

| Argument | Description | Example value |
|----------|-------------|---------------|
| `key` | XML tag | `"price"` |
| `value` | Content | `10` |
| `attributes` | Attributes of the tag | `["currency": "EUR"]` |

## Example

```swift
import SOAPEngine

func helpers() {
    let result: [String: Any] = ["User": ["Name": "Anna"]]
    let name: String? = result.keyPath("user.name")
    print(name ?? "")

    let soap = SOAPEngine()
    soap.setParam(SOAPEngine.Dictionary(forKey: "price", value: 10, attributes: ["currency": "EUR"]),
                  forKey: "item")
}
```

---

**Next:** [Troubleshooting](Troubleshooting)
