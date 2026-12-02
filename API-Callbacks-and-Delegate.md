The events of a call can be followed with a closure, a method of the delegate or a notification (the two `Progress` events have no notification).

- Network and reply events run on the queues of the library, not on the main one.
- `didBeforeSendingURLRequest`, and a failure found before sending, run on the thread that calls `requestURL`, which can be the main one: see [Threads and updating the UI](Threads-and-the-Main-Queue).

## Closures

Each function below sets one closure and returns the engine, so you can chain them.

| Function | Closure type | Receives | Returns |
|----------|--------------|----------|---------|
| `didBeforeSendingURLRequest(_:)` | `didBeforeSendingURLRequest`: `(URLRequest?) -> URLRequest?` | the request | the request to send; `nil` keeps it |
| `didSendDataSize(_:)` | `didSendDataSize`: `(Int64, Int64) -> Void` | bytes sent so far, bytes to send: `32768, 100000` | |
| `didResponseCode(_:)` | `didReceiveResponse`: `(URLResponse?, Int) -> Bool` | response, status: `200` | `false` stops the transfer. With it, the delegate method `didReceiveResponse` is not called |
| `didReceiveDataSize(_:)` | `didReceiveDataSize`: `(Int64, Int64) -> Void` | bytes received so far, bytes expected (zero or less if unknown) | |
| `didBeforeParsingResponseData(_:)` | `didBeforeParsingResponseData`: `(Data?) -> Data?` | the data, **not verified**, also for signed requests | the data to read |
| `didComplete(_:)` | `didComplete<T>`: `(T?, Int) -> Void` | result and status: `["SayHelloResult": "Hello"], 200` | |
| `didFailed(_:)` | `didFailed`: `(Int, Error?) -> Void` | status or error code (it can be `200`) and error | |
| `didSendedProgress(_:)` | `didSendedProgress`: `(Progress) -> Void` | upload progress | |
| `didReceivedProgress(_:)` | `didReceivedProgress`: `(Progress) -> Void` | download progress | |
| `didMimeParts(_:)` | `didMimeParts`: `([MIME]) -> Void` | the MIME parts, with `enableMTOM` | |

The type `T` of `didComplete` is `SOAPEngine.Dictionary`, `String` (JSON text), `Data` (JSON) or a `Decodable` type. If the reply cannot be decoded, `didFailed` is called.

## Delegate: `SOAPEngineProtocol`

Every method is optional. All of them start with the engine, `soapEngine`.

| Method | Description |
|--------|-------------|
| `soapEngine(_:didBeforeSendingURLRequest:)` | Return the request to send, or `nil` to keep it |
| `soapEngine(_:didSendDataSize:_:)` | Bytes sent so far and bytes to send |
| `soapEngine(_:didReceiveResponse:_:)` | Response and status. Return `false` to stop the transfer |
| `soapEngine(_:didReceiveDataSize:_:)` | Bytes received so far and bytes expected |
| `soapEngine(_:didBeforeParsingResponseData:)` | Data before parsing, not verified. `nil` keeps it; empty data means nothing is read |
| `soapEngine(_:didCompleted:)` | The call ended, with the status |
| `soapEngine(_:didCompletedWithData:_:)` | The result as JSON data |
| `soapEngine(_:didCompletedWithDictionary:_:)` | The result as a dictionary |
| `soapEngine(_:didFailed:_:)` | Status or error code, and error |
| `soapEngine(_:didSendedProgress:)` | Upload progress |
| `soapEngine(_:didReceivedProgress:)` | Download progress |
| `soapEngine(_:didMimeParts:)` | MIME parts of an MTOM reply |

## Notifications: `SOAPEngine.Nofitication`

The object of each notification is the engine. The name `Nofitication` is written this way in the library.

| Name | Value of the name | `userInfo` keys |
|------|-------------------|-----------------|
| `didBeforeSendingURLRequest` | `SOAPEngineDidBeforeSendingURLRequest` | `request` (`NSMutableURLRequest`: your changes are sent) |
| `didSendDataSize` | `SOAPEngineDidSendDataSize` | `size` (latest piece), `totalSize` |
| `didReceiveResponseCode` | `SOAPEngineDidReceiveResponseCode` | `statusCode`, `response` |
| `didReceiveDataSize` | `SOAPEngineDidReceiveDataSize` | `size` (latest piece), `data` (that piece), `totalSize` (`0` if unknown) |
| `didBeforeParsingResponseData` | `SOAPEngineDidBeforeParsingResponseString` | `statusCode`, `data` |
| `didFinishLoading` | `SOAPEngineDidFinishLoading` | `statusCode`, `dictionary`, `data` |
| `didFailWithError` | `SOAPEngineDidFailWithError` | `statusCode`, `error` |
| `didMimeParts` | `SOAPEngineDidMimeParts` | `mime` (`[MIME]`) |

The keys are the constants of `SOAPEngine.Nofitication.Key`. Each value is the same text as its name.

| Key | Content of `userInfo` |
|-----|-----------------------|
| `statusCode` | HTTP status or error code, for example `200` |
| `dictionary` | The result as a dictionary |
| `data` | Binary data |
| `request` | The request |
| `response` | The `URLResponse` |
| `mime` | The MIME parts |
| `error` | The error |
| `size` | Bytes of the latest piece |
| `totalSize` | Bytes to send, or expected |

---

**Next:** [Authentication and security](API-Authentication-and-Security)
