Here you send a request to a service and read its reply. The example calls an operation named `SayHello`, which takes a `name` and answers with a greeting. See [What Is SOAP](What-Is-SOAP) if these words are new to you.

## The code

```swift
import Foundation
import SOAPEngine

final class Greeter {
    private let soap = SOAPEngine()

    func greet(_ name: String) {
        // 1. the namespace of this service ends with "/"
        soap.actionNamespaceSlash = true

        // 2. the parameters
        soap.clearValues()
        soap.setParam(name, forKey: "name")

        // 3. what to do with the reply
        soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, statusCode) in
            let body = result?["Body"] as? [String: Any]
            let response = body?["SayHelloResponse"] as? [String: Any]
            let greeting = response?["SayHelloResult"] as? String
            DispatchQueue.main.async {
                print(greeting ?? "no greeting")
            }
        }

        soap.didFailed { @Sendable statusCode, error in
            DispatchQueue.main.async {
                print("Error \(statusCode): \(error?.localizedDescription ?? "")")
            }
        }

        // 4. the request: address and SOAPAction
        soap.requestURL("https://example.com/service.asmx",
                        soapAction: "http://example.com/SayHello")
    }
}
```

Call it with `Greeter().greet("Anna")`.

## What happens

1. **Namespace.** SOAPEngine takes the namespace from the SOAPAction, by removing its last part: from `http://example.com/SayHello` it gets `http://example.com`. If the namespace of your service ends with `/`, as in `http://tempuri.org/`, set `actionNamespaceSlash = true`. [Reading a WSDL](Reading-a-WSDL) shows where to look.
2. **Parameters.** The key is the name that the service expects, spelled exactly. `clearValues()` removes the parameters and attachments prepared before.
3. **Closures.** Set them **before** `requestURL`: a request keeps the closures that exist when it starts.
4. **Request.** `requestURL` returns at once. The reply arrives later, in one of the two closures.

The closures run on a **background thread**:

- Use `DispatchQueue.main.async` before you change the user interface.
- `@Sendable` tells Swift exactly this.
- Keep it: new Xcode projects may treat all your code as main thread code (*main actor*), and without it Swift 6 reports a data race while the app runs.

## The reply

`result` is a dictionary. When the service returns a **single value**, as here, it holds the whole body:

```text
["Body": ["SayHelloResponse": ["SayHelloResult": "Hello, Anna!"]]]
```

When the service returns an **object**, for example a book, you get its fields directly:

```text
["Title": "First", "Pages": "100"]
```

- All values read this way are text.
- Print `result` once to see the shape of the reply of your service.
- A list with one item arrives as a dictionary, not as an array.

## Common errors

| What you see | Likely cause |
|--------------|--------------|
| an error with the message of the server, often with status 500 | the service answered with a SOAP fault: read the message |
| the service ignores your values, or says they are missing | wrong namespace (try `actionNamespaceSlash`) or a parameter name spelled differently |
| status 404 | wrong address |
| a message about *App Transport Security* | the address starts with `http://`. Use `https://`, or see Apple's documentation of `NSAppTransportSecurity` |

---

**Next:** [Using SOAPEngine from Objective-C](Using-SOAPEngine-from-Objective-C)
