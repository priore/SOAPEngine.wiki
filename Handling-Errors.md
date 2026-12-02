A request ends in one of two ways: `didComplete` or `didFailed`. After `cancel()` it calls neither, unless one was already being delivered on another thread.

## Example

```swift
import Foundation
import SOAPEngine

func callAndHandleErrors() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true

    soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, status) in
        print("ok", result ?? [:])
    }

    soap.didFailed { @Sendable status, error in
        let code = (error as NSError?)?.code
        if code == NSURLErrorTimedOut {
            print("The server did not answer in time")
        } else if status == 401 || status == 135 {
            print("Wrong or missing login")
        } else {
            print(status, error?.localizedDescription ?? "")
        }
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/SayHello")
}
```

## SOAP faults

A **fault** is the error message written by the service itself.

- It usually comes with HTTP status 500.
- `didFailed` receives that status, and `error.localizedDescription` is the message of the service, for example *"The name is required."*
- The code of the fault, as the service writes it, is in `userInfo` under `SOAPEngine.faultCodeKey`.
- For a SOAP 1.2 fault with subcodes, `SOAPEngine.faultSubcodesKey` gives them as an array of texts, the outermost first.
- The message, the code and each subcode are cut to at most 1000 Unicode scalars, because anyone may have written the reply.
- A fault with an empty text has the message *"SOAP fault without a message!"*.
- For [signed requests](XML-Signature-and-Encryption), the text of an error that cannot be verified is kept apart: see that page.

## What you can receive

`didFailed` gives two numbers: `status` (its first argument) and the code of the error, `(error as NSError?)?.code`. These are measured values:

| Situation | `status` | error code | Message |
|-----------|----------|------------|---------|
| SOAP fault | 500 | -1 * | the message of the service |
| wrong address | 404 | 404 | `not found` |
| login needed, none given | 401 | 401 | `unauthorized` |
| login asked and refused | **135** | 135 | `Could not authenticate you!` |
| timeout | **-1** | -1001 (`NSURLErrorTimedOut`) | `The request timed out.` |
| server not reachable | **-1** | -1004 | `Could not connect to the server.` |
| the reply is a web page, not SOAP | -1017 | -1017 | `The reply is not a SOAP message!` |
| MTOM reply with `enableMTOM` off | -1017 | -1017 | `The reply is a MIME message: set enableMTOM to read it!` |
| invalid address | -1002 | -1002 | `Invalid type of url!` |
| invalid parameter name | -1015 | -1015 | `"bad name" is not a valid XML name: …` |
| password set after the parameters | -1205 | -1205 | `Set the encryptionPassword before the parameters: …` |
| password or mode changed after the parameters | -1205 | -1205 | `The encryption changed after the parameters were added: …` |
| REST with an authorization of the SOAP header | -1205 | -1205 | `This authorization is written in the SOAP header, which REST does not have: …` |
| value that cannot be encrypted | -1015 | -1015 | `A value cannot be encrypted: …` |
| attachment without MTOM | -1015 | -1015 | `A MIME attachment requires enableMTOM with a SOAP version: …` |
| line break or other control character in the id, type, encoding or disposition of an attachment | -1015 | -1015 | `A control character in the id, type, encoding or disposition of a MIME part: …` |
| control character, double quote or backslash in the SOAP action or `soapActionRequest` | -1015 | -1015 | `A control character, a quote or a backslash in the SOAP action: …` |
| `excludedParams` of an Objective-C class that is not an array of strings | -1015 | -1015 | `excludedParams is not an array of strings: …` |
| tuple or `enum` with associated values that holds a type with excluded properties | -1015 | -1015 | `A value with excluded properties cannot be sent as its description: …` |
| attachment in the SOAP `header` | -1015 | -1015 | `A MIME value in the SOAP header is not supported: …` |
| image that cannot be converted | -1015 | -1015 | `An image cannot be converted to PNG: …` |
| reply over `maximumReplySize` | -1103 | -1103 | `The reply is longer than 100 bytes …` |
| reply refused by `maximumAttributes` | -1017 | -1017 | `The XML is refused: …` |
| your type does not match the reply (wrong type) | 4864 | 4864 | a decoding message |
| your type needs a key or a value that the reply does not have | 4865 | 4865 | a decoding message |

\* For a fault, the code is the `faultcode` (SOAP 1.2: `Code`) when this is a number.

- For a timeout or a lost connection, `status` is -1 only when no reply had started: after the HTTP headers it is the HTTP status. Test the **error code**.
- Different problems have code -1017: tell them apart by the message.
- **So:** use `status` for HTTP and login errors (135, 401, 404, 500), and the **error code** for network errors.

## Synchronous requests

`syncRequestURL` **throws** these errors instead: see [Synchronous requests](Synchronous-Requests).

## Replies that look successful

- A successful HTTP reply that is not a SOAP message is an error.
- An empty successful reply is a success with no result.

---

**Next:** [Send and receive files](Sending-and-Receiving-Files)
