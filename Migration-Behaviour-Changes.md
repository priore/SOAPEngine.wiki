These changes **compile without errors**. Test them.

## Running

| Subject | In 2.0 |
|---------|--------|
| `requestTimeout` | default 60 s (1.x: 20) |
| sync requests | block the calling thread |
| threads | callbacks on a background thread; in projects with *main actor by default* mark closures `@Sendable` |
| `cancel()` | no more events (unless one is being delivered), and the engine can be reused |
| upload size | the `didSendDataSize` closure gives bytes **sent so far** and bytes to send (1.x: latest piece and bytes to send). The deprecated methods and the notification are unchanged |
| download size | the closures get the total received **so far**, and -1 when the total is unknown. The notification keeps the new piece, and 0 |
| settings | a request keeps those present when it starts |
| engine values | `statusCode`, `response`, `mimeParts` change when a request ends |

## What is sent

- `&`, `<`, `>` are always escaped.
  - CDATA is kept.
  - **Attribute values are always escaped**: values that you escaped yourself are now escaped twice.
- Invalid names or characters, a colon in `soapNamespace`, or text that the encoding cannot write: the request is **not sent**.
- Without a sub-key:
  - binary data in arrays is `base64Binary` (1.x: `string`)
  - booleans are `boolean` (1.x: `double` 1/0)
  - For the old XML, set `legacyArrayItemNames = true` **before** the parameters.
- Images are sent as [PNG files](Sending-and-Receiving-Images) (1.x: raw pixels).
  - An image that cannot be converted stops the request.
- With `xsdDataTypes`:
  - a `Double` inside an array is declared `double` (1.x: `float`)
  - a `Date` is declared `date` when the format has no time
- Dates use the Gregorian calendar and the `en_US_POSIX` rules, whatever the settings of the device.
- Dictionary keys, attributes and set items are sent in sorted order.
- `soapActionRequest` is `nil` unless you set it: each request sends its own action.
- A request no longer changes your settings.
- An empty reply envelope with another namespace may cause **one more send** with the other `actionNamespaceSlash`.
  - Signed and REST requests are never repeated.

## Security

- Login questions are answered only for the host, port and scheme of the request (or `http` to `https` on the same host).
  - Basic only over `https`.
  - Stored system credentials are not used.
- **Pinning** requires exactly the pinned certificate, also with `selfSigned`: an old pin now refuses the connection.
- Every WS-Security request has a new nonce and time.
- Digest headers have quoted values.
  - `.digest_RCF2617` follows RFC 2617.
  - `.digest` keeps the older form, without quality of protection.
- **AES256: set the password before the parameters**, otherwise the request is [not sent](AES256-Values).
  - The default format is that of 1.x (ECB).
- New [limits](Limits-for-Untrusted-Services) on the XML received (`maximumAttributes`, on by default).

## Replies

- A SOAP fault is reported with its message, also with status 500.
- A successful reply that is not SOAP is an error.
- An empty successful reply is a success without result.
- After an error, the earlier result is no longer readable.
- `didBeforeParsingResponseData`:
  - a closure returning `nil` stops the reading
  - a delegate returning `nil` keeps the data
- The library prints no requests or replies: use [the hooks](Inspecting-Requests-and-Replies).

---

**Next:** [Documentation for version 1.x](Version-1x-Documentation)
