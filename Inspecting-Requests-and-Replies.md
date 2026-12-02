The library does not print your messages. Two hooks let you see them.

## Print both

> **Warning.** What you print holds passwords, tokens and personal data, and can be read in the device log. Use this only while developing, with test accounts, and remove it afterwards.

```swift
import Foundation
import SOAPEngine

func attachLogging(to soap: SOAPEngine) {
    #if DEBUG   // never log in a released app: messages may hold passwords
    soap.didBeforeSendingURLRequest { @Sendable request in
        print("SEND", request?.httpMethod ?? "", request?.url?.absoluteString ?? "")
        print(request?.allHTTPHeaderFields ?? [:])
        print(String(data: request?.httpBody ?? Data(), encoding: .utf8) ?? "(binary)")
        return request                      // return it, unchanged
    }

    soap.didBeforeParsingResponseData { @Sendable data in
        print("RECEIVE", String(data: data ?? Data(), encoding: .utf8) ?? "(binary)")
        return data                         // return it, or nothing is read
    }
    #endif
}
```

- Call it before `requestURL`.
- There is one closure per event.
  - These two **replace** any closure that you set for the same events.
  - A later closure replaces them.
- If your app already changes the request or the reply there, add the `print` lines to your closure instead.

## Compare with a working request

Tools such as **SoapUI** or **Postman** can build a request from the WSDL. When their request works and yours does not, compare:

1. the address;
2. `SOAPAction` (or `Content-Type` for SOAP 1.2);
3. the namespace of the operation element;
4. the names and order of the parameters;
5. the SOAP header.

## Before you share a log

Remove passwords, tokens, personal data and real addresses.

- Headers that the system adds, and the answers to login questions, are not shown by these hooks.
- For signed requests, the received data are not yet verified.

---

**Next:** [Frequently asked questions](FAQ)
