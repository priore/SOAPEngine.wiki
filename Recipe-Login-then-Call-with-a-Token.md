A common case: first you call a login operation, which returns a token; then you use the token in the next calls.

## Code

```swift
import SOAPEngine

/// Makes an engine with the settings shared by all the calls.
nonisolated func makeEngine() -> SOAPEngine {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    return soap
}

func loginAndLoadProfile(user: String, password: String) {
    // 1. log in
    let login = makeEngine()
    login.setParam(user, forKey: "user")
    login.setParam(password, forKey: "password")

    login.didComplete { @Sendable (result: SOAPEngine.Dictionary?, _) in
        guard let token = result?["Token"] as? String else {
            print("no token in the reply")
            return
        }
        loadProfile(token: token)          // 2. the next call
    }

    login.didFailed { @Sendable status, error in
        print("login failed", status)
    }

    login.requestURL("https://example.com/service.asmx",
                     soapAction: "http://example.com/Login")
}

nonisolated func loadProfile(token: String) {
    let soap = makeEngine()
    soap.authorization = SOAPEngine.AuthorizationType(token: token)

    soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, _) in
        print("hello", result?["Name"] as? String ?? "")
    }

    soap.didFailed { @Sendable status, error in
        print(status == 401 ? "log in again" : error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetProfile")
}
```

## Notes

- The password and the token travel inside the messages: use **`https`** only.
- A token that the server does not accept usually gives status 401. Status 135 means that the server asked for a user name and password and refused them.
- Operation and field names (`Login`, `Token`, `GetProfile`) are those of the example service.
- Keep the token in the Keychain, not in a plain file.
- Each call uses a new engine, so no setting is carried over by mistake.
- More about tokens: [Tokens and custom headers](Tokens-and-Custom-Headers).

---

**Next:** [A SwiftUI list from a service](Recipe-SwiftUI-List)
