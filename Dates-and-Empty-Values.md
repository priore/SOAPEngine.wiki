Dates and missing values are frequent causes of refused requests. This page shows what is sent.

## Dates

By default a `Date` is sent as a **day only**, in the time zone of the device: `2026-03-05`. For date and time, set `dateFormat` **before** the parameters:

```swift
import Foundation
import SOAPEngine

func prepareDate() {
    let soap = SOAPEngine()
    soap.dateFormat = "yyyy-MM-dd'T'HH:mm:ssXXXXX"
    soap.setParam(Date(), forKey: "when")
}
```

On a device set to Italian time this sends `<when>2026-03-05T15:30:00+01:00</when>`.

- Dates are written with the Gregorian calendar and the fixed `en_US_POSIX` rules, whatever the language and calendar of the device.
- The time zone is that of the device.
- If your service needs, for example, UTC, **write the text yourself** and send a `String`:

```swift
import Foundation
import SOAPEngine

func prepareDateAsText() {
    let soap = SOAPEngine()
    let formatter = ISO8601DateFormatter()   // same text on every device, in UTC
    soap.setParam(formatter.string(from: Date()), forKey: "when")
}
```

## Empty and missing values

| You pass | Sent |
|----------|------|
| `""` | `<note></note>` |
| `nil` | nothing at all |
| `NSNull()` | `<note xsi:nil="true" />` |
| `nil`, with `replaceNillable = true` | `<note xsi:nil="true" />` |

```swift
import SOAPEngine

func prepareMissingValue() {
    let soap = SOAPEngine()
    soap.replaceNillable = true          // set it before the parameters
    let note: String? = nil
    soap.setParam(note, forKey: "note")  // <note xsi:nil="true" />
}
```

- `xsi:nil="true"` means "this value is empty on purpose".
- Leaving the element out means "I did not send it".
- Services may treat the two differently.

---

**Next:** [Custom SOAP header and envelope](Custom-Header-and-Envelope)
