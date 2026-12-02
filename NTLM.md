**NTLM** is the login of Windows networks, often called *Windows Authentication* or *Integrated Authentication* on IIS servers.

## Example

You need no special type: give the user name and password, and the library answers the server.

```swift
import SOAPEngine

func callWithWindowsLogin(username: String, password: String) {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.authorization.username = username
    soap.authorization.password = password

    soap.didComplete { @Sendable (r: SOAPEngine.Dictionary?, _) in
        print(r ?? [:])
    }

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetBook")
}
```

## Notes

- If your account belongs to a domain, try the user name as `DOMAIN\username` (written `"DOMAIN\\username"` in Swift). Domain accounts have not been tried by the library's authors.
- The login goes only to the host of the request: see [Basic and Digest](Basic-and-Digest).
- Over `http` an attacker on the network can capture the answer and attack it offline or relay it. Use `https`.
- A wrong password is reported once through `didFailed`, with status **135**, *"Could not authenticate you!"*.

## Checked with

NTLM was checked against a WCF service on Windows, with a local Windows user.

**Kerberos** (Negotiate) has not been tried.

---

**Next:** [WS-Security user name](WS-Security-Username)
