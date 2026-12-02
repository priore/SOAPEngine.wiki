The values that the library gives back. For errors in general read [Errors and SOAP faults](Handling-Errors).

## `SOAPEngine.RequestResult`

What one `async` call returned. It is not `Sendable`: decode it before you pass it to another actor.

| Member | Type | Description | Example value |
|--------|------|-------------|---------------|
| `statusCode` | `Int` | HTTP status | `200` |
| `response` | `URLResponse?` | Response of the server | |
| `dictionary` | `SOAPEngine.Dictionary?` | The reply, `nil` when it is empty | `["SayHelloResult": "Hello"]` |
| `data` | `Data?` | The dictionary as JSON | `{"SayHelloResult":"Hello"}` |
| `mimeParts` | `[MIME]` | MTOM attachments. The delegate receives the same objects | `[]` |
| `decode(_:)` | `throws -> T` | Decodes `data` into a `Decodable` type; throws if there is no data | |
| `init(statusCode:response:dictionary:data:mimeParts:)` | initializer | For the tests of your application. `decode` reads `data`, not `dictionary` | |

## `SOAPEngine.RequestError`

The failure of an `async` call.

| Member | Type | Description | Example value |
|--------|------|-------------|---------------|
| `statusCode` | `Int` | The status of `didFailed`: HTTP, `NSURLError`, `200` or another error code | `500` |
| `underlying` | `Error` | The same error that closures and delegates receive | |
| `errorDescription` | `String?` | Description of `underlying` | |
| `init(statusCode:underlying:)` | initializer | For the tests of your application | |

## `SOAPEngine.RequestEvent`

The events of `streamRequestURL`.

| Case | Description | Example value |
|------|-------------|---------------|
| `didSendDataSize(current:total:)` | Bytes sent so far and bytes to send | `32768, 100000` |
| `didReceiveDataSize(current:total:)` | Bytes received so far and expected (zero or less if unknown) | `4096, -1` |
| `didComplete(_:)` | The reply, always last | a `RequestResult` |

## `SOAPEngine.MIME`

A part of an MTOM message. `MIME` is a short name for it.

| Member | Type | Description | Example value |
|--------|------|-------------|---------------|
| `init()` | initializer | Empty part with a random id | |
| `init(data:)` | initializer | Part with data; the type is guessed from its first bytes, so set it when you know it | |
| `id` | `String` | Content-ID | `"3f2a9c..."` |
| `type` | `String` | Content-Type, default `application/octet-stream` | `"application/pdf"` |
| `encoding` | `String` | Content-Transfer-Encoding, default `binary` | `"binary"` |
| `disposition` | `String?` | Content-Disposition | `"attachment; filename=a.pdf"` |
| `data` | `Data` | The content | |
| `attributes` | `[String: String]` | Attributes of the XML `Include` tag | `["href": "cid:3f2a9c..."]` |

---

**Next:** [Enumerations](API-Enums)
