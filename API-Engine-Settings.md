The properties of `SOAPEngine`. A call keeps the settings it has when it starts: a later change does not reach it. Objects inside `header` and `envelope` are the exception: they are not copied.

## Creating an engine

| Member | Type | Description |
|--------|------|-------------|
| `SOAPEngine()` | initializer | A new engine with the default settings |
| `SOAPEngine.share` | `SOAPEngine` | A shared instance. Parameters and settings belong to the instance: tasks or threads that call services together need an engine each |
| `description` | `String` | URL, SOAPAction and method name of the latest request prepared |

## Message format

| Property | Type | Default | Description | Example value |
|----------|------|---------|-------------|---------------|
| `version` | `SOAPEngine.Version` | `.version_1_1` | SOAP version | `.version_1_2` |
| `encoding` | `String.Encoding` | `.utf8` | Encoding of the request, and of the JSON text of a reply | `.isoLatin1` |
| `soapNamespace` | `String` | `"soap"` | Prefix of the envelope tags | `"soapenv"` |
| `envelope` | `Any?` | `nil` | Extra attributes of the `Envelope` tag, as text or `[String: String]` | `["xmlns:tmp": "http://example.com"]` |
| `header` | `Any?` | `nil` | SOAP header of the `.custom` authorization, as XML text or dictionary. XML text is written as it is: escape your values | `["Credentials": ["Token": "abc123"]]` |
| `bodyAttributes` | `[String: String]` | `[:]` | Attributes of the `Body` tag | `["Id": "body"]` |
| `actionAttributes` | `[String: String]?` | `nil` | Attributes of the operation tag | `["version": "2"]` |
| `actionNamespaceSlash` | `Bool` | `false` | Adds a final `/` to the namespace of the operation; not applied when the SOAPAction contains `#` | `true` |
| `actionQuotes` | `Bool` | `false` | Puts the SOAPAction header between quotes. An action with characters other than letters, digits and `_` is always quoted | `true` |
| `soapActionRequest` | `String?` | `nil` | SOAPAction header to send instead of that of each request | `"http://example.com/IService/SayHello"` |
| `defaultTagName` | `String` | `"input"` | Tag of a value without key, and of containers inside an array without sub-key | `"item"` |
| `dateFormat` | `String` | `"yyyy-MM-dd"` | Format of `Date` values. Set it before the parameters | `"yyyy-MM-dd'T'HH:mm:ss"` |
| `xsdDataTypes` | `Bool` | `false` | Adds `xsi:type` to the values. Set it before the parameters | `true` |
| `replaceNillable` | `Bool` | `false` | Writes `nil` values as `xsi:nil="true"` | `true` |
| `escapingHTML` | `Bool` | `false` | Also escapes quotes in text values | `true` |
| `prefixObjectName` | `NSString?` | `nil` | Prefix of class names to replace when a class name is a tag | `"MyApp"` |
| `replacePrefixObjectName` | `NSString?` | `nil` | Replacement of that prefix | `""` |
| `restMethod` | `SOAPEngine.HTTPMethod` | `.post` | HTTP method of the REST mode | `.get` |
| `enableMTOM` | `Bool` | `false` | Sends and reads MTOM attachments | `true` |

## Reading the reply

| Property | Type | Default | Description | Example value |
|----------|------|---------|-------------|---------------|
| `xPath` | `String` | the elements of the result (`version = .rest` sets it to `.`, the whole reply) | What the result contains. `/*/*` gives the whole body and header | `"//User"` |
| `retrievesAttributes` | `Bool` | `false` | A value arrives as `value` and `attributes`; an element with children gets an `attributes` key next to its children | `true` |
| `maximumReplySize` | `Int` | `0` (no limit) | Largest reply or WSDL, in bytes once decompressed | `10_000_000` |
| `maximumAttributes` | `Int` | `1000` | Most attributes of one element in a reply or WSDL. `0` or less checks nothing (for a signed request it only removes the limit) | `100` |

## Connection

| Property | Type | Default | Description | Example value |
|----------|------|---------|-------------|---------------|
| `requestTimeout` | `TimeInterval` | `60` | Timeout in seconds | `30` |
| `userAgent` | `String` | `"SOAPEngine"` | User-Agent header | `"MyApp/1.0"` |
| `cachePolicy` | `URLRequest.CachePolicy` | `.reloadIgnoringLocalCacheData` | Cache policy of the request | `.useProtocolCachePolicy` |
| `requestQueue` | `DispatchQueue?` | a queue of the engine | Queue of the network events | `DispatchQueue(label: "net")` |
| `parsingQueue` | `DispatchQueue?` | a queue of the engine | Queue that reads the reply; `nil` reads it where it arrives | `DispatchQueue(label: "parse")` |

## Security

| Property | Type | Default | Description | Example value |
|----------|------|---------|-------------|---------------|
| `authorization` | `SOAPEngine.AuthorizationType` | type `.none` | Method and credentials: see [Authentication and security](API-Authentication-and-Security) | |
| `certificates` | `[SOAPEngine.Certificate]` | `[]` | Client, pinning, signing and encryption certificates | |
| `selfSigned` | `Bool` | `false` | Accepts self-signed certificates. Without a `.pinning` certificate **any** server certificate is accepted: not for production | `true` |
| `requiresSignatureConfirmation` | `Bool` | `false` | For a signed request, the reply must confirm its signature. Only for services that send it | `true` |
| `encryptionPassword` | `String?` | `nil` | AES256 of the parameter and reply values; empty means off. Set it before the parameters | `"secret"` |
| `encryptionMode` | `SOAPEngine.EncryptionMode` | `.ecb` | Block mode of that encryption. Set it before the parameters | `.cbc` |
| `SOAPEngine.faultCodeKey` | `String` | `"SOAPEngineFaultCode"` | Key of `userInfo` with the code of a SOAP fault, a text | |
| `SOAPEngine.faultSubcodesKey` | `String` | `"SOAPEngineFaultSubcodes"` | Key of `userInfo` with the subcodes of a SOAP 1.2 fault, `[String]`, outermost first | |
| `SOAPEngine.unverifiedFaultStringKey` | `String` | `"SOAPEngineUnverifiedFaultString"` | Key of `userInfo` with the text of a fault that could not be verified. Anyone could have written it | |

## State of the latest call

Read only, except `delegate`. With several calls at the same time, use the values of each call: the `statusCode` of the callbacks, or `RequestResult`.

| Property | Type | Description | Example value |
|----------|------|-------------|---------------|
| `currentRequestURL` | `URL?` | URL of the latest request prepared | `https://example.com/service.asmx` |
| `soapAction` | `String?` | Its SOAPAction | `"http://example.com/SayHello"` |
| `methodName` | `String?` | Its method name | `"SayHello"` |
| `response` | `URLResponse?` | Response of the latest call that ended | an `HTTPURLResponse` |
| `mimeParts` | `[MIME]` | MIME parts of the latest call that ended | `[]` without MTOM |
| `delegate` | `SOAPEngineProtocol?` | Receiver of the delegate methods. The reference is weak | `self` |

---

**Next:** [Parameters](API-Parameters)
