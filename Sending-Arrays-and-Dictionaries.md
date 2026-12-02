Services often want a list of values, or a group of values with names. Pass a Swift array, set or dictionary.

## A list

`subKeyName` is the name of each item. Look in the WSDL for the name that the service expects.

```swift
import SOAPEngine

func prepareList() {
    let soap = SOAPEngine()
    soap.setParam(["Anna", "Luca"], forKey: "names", subKeyName: "name")
}
```

```xml
<names><name>Anna</name><name>Luca</name></names>
```

Without `subKeyName`, each item is named after its type: `string`, `int`, `boolean`, `base64Binary`:

```xml
<numbers><int>1</int><int>2</int></numbers>
```

## A group of values

A dictionary becomes one element with a child for each key. Keys are sent in **ascending character order** (capital letters before lowercase). If your service needs another order, use a [struct](Sending-Custom-Objects).

```swift
import SOAPEngine

func prepareOrder() {
    let soap = SOAPEngine()
    let customer: [String: Any] = ["name": "Anna", "phones": ["111", "222"]]
    soap.setParam(["customer": customer], forKey: "order")
}
```

```xml
<order>
  <customer>
    <name>Anna</name>
    <phones><string>111</string><string>222</string></phones>
  </customer>
</order>
```

## A list of groups

```swift
import SOAPEngine

func prepareItems() {
    let soap = SOAPEngine()
    let items: [[String: Any]] = [["id": 1], ["id": 2]]
    soap.setParam(items, forKey: "items", subKeyName: "item")
}
```

```xml
<items><item><id>1</id></item><item><id>2</id></item></items>
```

## More

- **Sets** are sent in sorted order: `Set([3, 1, 2])` sends 1, 2, 3.
- **A list inside a list** gets the name `input`: `[[1, 2]]` is sent as `<matrix><input><int>1</int><int>2</int></input></matrix>`. Change that name with `soap.defaultTagName`.
- Coming from 1.x? Binary data and booleans in arrays have new default names: see [Behaviour changes](Migration-Behaviour-Changes).

---

**Next:** [Your own classes, structs and enums](Sending-Custom-Objects)
