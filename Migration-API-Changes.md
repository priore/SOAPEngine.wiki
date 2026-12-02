Replace the deprecated names when you can. The compiler shows most of them. Each name on the right leads to the page that explains it. For complete code, see the **before and now examples**: [requests and replies](Migration-Examples-Requests) and [login, security and settings](Migration-Examples-Security-and-Settings).

## Setting values

| 1.x | 2.0 |
|-----|-----|
| `setValue:forKey:`, `setIntegerValue:`, `setFloatValue:`, `setDoubleValue:`, `setLongValue:` | [`setParam`](Sending-Parameters) |
| `setValue:forKey:subKeyName:` | [`setParam` with a sub-key](Sending-Arrays-and-Dictionaries) |
| `setValue:forKey:attributes:` | [`setParam` with `attributes`](XML-Attributes) |
| `setImage:forKey:` | [`setParam` with JPEG or PNG data](Sending-and-Receiving-Images) |
| `dictionaryForKey:value:attributes:` | [`SOAPEngine.ValueAttributes`](XML-Attributes), or `SOAPEngine.Dictionary(forKey:value:attributes:)` |

## Login and certificates

| 1.x | 2.0 |
|-----|-----|
| `login:password:` and its variants | [`authorization`](Authentication) `= SOAPEngine.AuthorizationType(…)` |
| `authorizationMethod` | [`authorization.type`](Authentication) |
| `username`, `password` | [`authorization.username`, `.password`](Authentication) |
| `realm` | [`authorization.realm`](Basic-and-Digest) |
| `token` | [`authorization.token`](Tokens-and-Custom-Headers) |
| `email`, `signature` (PayPal) | [`authorization.email`, `.signature`](Authentication) |
| `clientCerficateName`, `clientCertificateName`, `clientCertificatePassword`, `clientCertificateMode` | [`certificates`](Client-Certificates-and-Pinning) |

## Requests

| 1.x | 2.0 |
|-----|-----|
| `requestURL:soapAction:value:` and `…value:forKey:` | [`setParam`](Sending-Parameters), then [`requestURL(_:soapAction:)`](Your-First-Request) |
| the variants with blocks (`complete…`, `failWithError:`) | [`didComplete` and `didFailed`](Using-Closures) |
| the variants with `receivedDataSize:`, `receivedProgress:` and the like | [progress closures](Progress-and-Timeouts) |
| `requestWSDL:operation:` | [`requestURL("…?wsdl", soapAction: "Operation")`](Calling-a-WSDL-URL), with `?wsdl` in lowercase |
| `syncRequestURL:soapAction:…error:` | [`try syncRequestURL(_:soapAction:)`](Synchronous-Requests) |
| `sharedInstance`, `manager` | [`SOAPEngine.share`](Advanced-Request-Control), or a new `SOAPEngine()` |

## Replies, delegate and notifications

| 1.x | 2.0 |
|-----|-----|
| `integerValue`, `floatValue`, `doubleValue`, `booleanValue`, `stringValue`, `numberValue`, `dateValue`, `isNull` | [the result of `didComplete`](Reading-the-Response) |
| `dictionaryValue`, `arrayValue`, `valueForKey:` | [the result dictionary, and its `keyPath`](Reading-the-Response) |
| `dataValue` | [`didComplete` with `Data?`](Getting-JSON-or-Data) |
| `responseHeader` | [`xPath`](Selecting-Data-with-XPath) (`"/*/*"` for the whole message) |
| `statusCode` | [the status given by the callbacks](Handling-Errors) |
| `SOAPEngineDelegate` | still works; the new one is [`SOAPEngineProtocol`](Using-the-Delegate) |
| `SOAPEngineDid…Notification` and `SOAPEngine…Key` | [`SOAPEngine.Nofitication` and `.Key`](Using-Notifications) |

In Objective-C the old methods stay available, many as deprecated. The global constants of notification names and keys are **not** provided there.

## Removed

| Removed | Instead |
|---------|---------|
| 3DES | [`encryptionPassword`](AES256-Values) (AES256), set **before** the parameters |
| social login (`SOAP_AUTH_SOCIAL`, `socialName`, `apiKey`) | get the token yourself, use [`.token`](Tokens-and-Custom-Headers); `SOAP_AUTH_SOCIAL` no longer compiles; `apiKey` and `socialName` compile but do nothing |
| `EncryptedData` (a single encrypted parameter; its value was sent in clear) | [`encryptionPassword`](AES256-Values) |
| `valuesToObject:` (still compiles but always returns `nil`) and `values(to:)` (no longer compiles) | [`Decodable` types](Decoding-into-Swift-Types) |
| `SOAPEngineXMLResponseKey` | the [`data` or `dictionary` keys](Using-Notifications) |
| license key | nothing: `licenseKey` does nothing |

---

**Next:** [Before and now: requests and replies](Migration-Examples-Requests)
