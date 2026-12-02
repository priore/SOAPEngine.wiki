This table shows how every Swift value becomes XML. The right column is what the library really sends.

| You pass | Example | Sent as (`forKey: "v"`) |
|----------|---------|--------------------------|
| `String` | `"a < b"` | `<v>a &lt; b</v>` |
| `Int`, `Int64` | `5` | `<v>5</v>` |
| `Double`, `Float` | `1.5` | `<v>1.5</v>` |
| `Bool` | `true` | `<v>true</v>` |
| `Decimal` | `Decimal(string: "12.34")!` | `<v>12.34</v>` |
| `Date` | see [Dates](Dates-and-Empty-Values) | `<v>2026-03-05</v>` |
| `Data` | `Data("hi".utf8)` | `<v>aGk=</v>` (Base64) |
| `UUID` | | `<v>12345678-1234-1234-1234-123456789012</v>` |
| `URL` | | `<v>https://example.com/a</v>` |
| `enum` with a raw value | `Color.red` | `<v>red</v>` (the raw value) |
| `enum` without | `Size.big` | `<v>big</v>` (the case name) |
| `""` | | `<v></v>` |
| `NSNull()` | | `<v xsi:nil="true" />` |
| `nil` | | nothing: see [Dates, empty and nil values](Dates-and-Empty-Values) |
| array or set | `["a", "b"]` | see [Arrays, sets and dictionaries](Sending-Arrays-and-Dictionaries) |
| dictionary | `["a": 1]` | see [Arrays, sets and dictionaries](Sending-Arrays-and-Dictionaries) |
| your struct or class | `Book(...)` | see [Your own classes, structs and enums](Sending-Custom-Objects) |
| `SOAPEngine.MIME` | a file | an MTOM attachment: see [MTOM: send a file](MTOM-Send-a-File) |
| `UIImage` (or `UIImageView`), `NSImage` (Mac) | | a PNG file as Base64: see [Images](Sending-and-Receiving-Images) |

## Type attributes (`xsi:type`)

Some old services want to know the type of each value:

```swift
import SOAPEngine

func prepareWithTypes() {
    let soap = SOAPEngine()
    soap.xsdDataTypes = true          // set it before the parameters
    soap.setParam("x", forKey: "text")
    soap.setParam(5, forKey: "number")
}
```

```xml
<text xsi:type="string">x</text>
<number xsi:type="int">5</number>
```

- A `Double` is declared as `double` and a `Float` as `float`.
- A `Date` is declared as `date` when `dateFormat` writes no time (as the default does), and as `dateTime` otherwise.
- Check what your service accepts.

## Reading is different

In a **reply**, every value is text: `5` arrives as `"5"`. See [Reading the response](Reading-the-Response).

---

**Next:** [Arrays, sets and dictionaries](Sending-Arrays-and-Dictionaries)
