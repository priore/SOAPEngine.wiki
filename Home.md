SOAPEngine is a library that lets your iOS, macOS, tvOS or watchOS app call a **SOAP web service**. You give it the address of the service, the name of the operation and the values to send. It writes the XML, sends it, and gives you the reply as Swift data.

> [!NOTE]
> **SOAPEngine 2.0 is a beta** (`2.0.0-beta.1`): it is complete and tested, but it has not been used in production yet. The limits are listed in [Known limitations](Known-Limitations).
>
> **Still using 1.x?** The pages for version 1.x are here: [Documentation for version 1.x](Version-1x-Documentation).

## A short example

```swift
import Foundation
import SOAPEngine

func sayHello() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true // the namespace of this service ends with "/"
    soap.setParam("Anna", forKey: "name")

    soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, statusCode) in
        print(result as Any)
    }

    soap.didFailed { @Sendable statusCode, error in
        print(error as Any)
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/SayHello")
}
```

`example.com` is a placeholder: use the address of your service.

## Where to start

Curious about the features? [What can you do](What-Can-You-Do) is a short tour.

1. Never used SOAP? Read [What Is SOAP](What-Is-SOAP).
2. [Installation](Installation): add the library to your project.
3. [Your First Request](Your-First-Request): send a request and read the reply, step by step.
4. [Reading a WSDL](Reading-a-WSDL): find the three values that every request needs.

- Writing Objective-C? See [Using SOAPEngine from Objective-C](Using-SOAPEngine-from-Objective-C).
- Using SwiftUI or `await`? See [Using SOAPEngine with SwiftUI and Async Await](Using-SOAPEngine-with-SwiftUI-and-Async-Await).

## Requirements

iOS 15, macOS 12, tvOS 15, watchOS 9 or later. For tvOS and watchOS only the builds are checked.

---

**Next:** [What can you do](What-Can-You-Do)
