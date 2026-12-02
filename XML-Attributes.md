An **attribute** is a value written inside the opening tag, like `order="asc"` in `<chapter order="asc">`. Some services require them.

## On a parameter

```swift
import SOAPEngine

func prepareAttributes() {
    let soap = SOAPEngine()
    soap.setParam("Genesis", forKey: "book", attributes: ["order": "asc"])
}
```

```xml
<book order="asc">Genesis</book>
```

## On elements inside a parameter

Wrap the value in `SOAPEngine.ValueAttributes`:

```swift
import SOAPEngine

func prepareInnerAttributes() {
    let soap = SOAPEngine()
    let book: [String: Any] = [
        "name": "Genesis",
        "chapter": SOAPEngine.ValueAttributes(value: 1, attributes: ["order": "asc"])
    ]
    soap.setParam(book, forKey: "Book", attributes: ["rack": "2"])
}
```

```xml
<Book rack="2">
  <chapter order="asc">1</chapter>
  <name>Genesis</name>
</Book>
```

## On the operation and on the Body

- `soap.actionAttributes = ["version": "2"]` adds attributes to the element of the operation: `<Save xmlns="http://example.com/" version="2">`
- `soap.bodyAttributes = ["id": "b1"]` adds them to the body: `<soap:Body id="b1">`

## Good to know

- Values are **always escaped**: `a "quote"` is sent as `a &quot;quote&quot;`. Do not escape them yourself.
- An attribute name that is not a valid XML name stops the request with an error.
- To read the attributes of a reply, set `retrievesAttributes = true`: see [Reading the response](Reading-the-Response).

---

**Next:** [Dates, empty and nil values](Dates-and-Empty-Values)
