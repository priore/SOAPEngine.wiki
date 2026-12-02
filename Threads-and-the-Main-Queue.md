Your app draws its screen on the **main thread**. The library answers on a **background thread**, so that the screen never waits for the network.

**Rule:** inside closures, delegate methods and observers, go back to the main thread before you touch the user interface.

## With DispatchQueue

```swift
import Foundation
import SOAPEngine

func showGreeting(in update: @escaping @Sendable (String) -> Void) {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.setParam("Anna", forKey: "name")

    soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, _) in
        // take what you need here, in the background
        let text = result?.keyPath("Body.SayHelloResponse.SayHelloResult") as? String ?? ""
        DispatchQueue.main.async { update(text) }   // then go to the main thread
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/SayHello")
}
```

## With MainActor

```swift
@MainActor
final class GreetingModel {
    var text = ""

    nonisolated func received(_ greeting: String) {
        Task { @MainActor in self.text = greeting }
    }
}
```

Pass to the main thread simple values (a `String`, your `Sendable` model), not the whole dictionary.

## `@Sendable`

Write `@Sendable` on your closures. It tells Swift that they run on another thread. In projects where all code is on the main actor by default, without it Swift 6 reports a data race while the app runs.

## Your own queues

`requestQueue` and `parsingQueue` choose where the library works: see [Change the request, queues and cache](Advanced-Request-Control). Use serial or background queues, not `.main`: reading a large reply takes time.

---

**Next:** [Several requests and cancel](Multiple-Requests-and-Cancel)
