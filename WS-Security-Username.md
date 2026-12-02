**WS-Security** is a SOAP standard for security. Its simplest form puts the user name and password in a **user name token** in the SOAP header.

## Example

```swift
import SOAPEngine

func callWithUsernameToken(username: String, password: String) {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.authorization = SOAPEngine.AuthorizationType(username: username,
                                                      password: password,
                                                      authorization: .wssSecurityText)

    soap.didComplete { @Sendable (r: SOAPEngine.Dictionary?, _) in
        print(r ?? [:])
    }

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.svc",
                    soapAction: "http://example.com/GetBook")
}
```

## Text or digest?

| Type | The password is sent | Choose it when |
|------|----------------------|----------------|
| `.wssSecurityText` | **as it is** | the service asks for `PasswordText`. This is the form that works with the built-in user name check of WCF |
| `.wssSecurity` | as a digest | the service asks for `PasswordDigest` |

With the text form the password travels readable inside the message: **always use `https`**. A digest is not encryption either: use `https` with it too.

## What is sent

```xml
<wsse:Security xmlns:wsse="…wssecurity-secext-1.0.xsd">
  <wsse:UsernameToken wsu:Id="Id-…">
    <wsse:Username>my-username</wsse:Username>
    <wsse:Password Type="…#PasswordText">my-password</wsse:Password>
    <wsse:Nonce>…</wsse:Nonce>
    <wsu:Created>2026-03-05T12:41:52.021Z</wsu:Created>
  </wsse:UsernameToken>
</wsse:Security>
```

## Nonce and time

- Every request gets a new random `nonce` and creation time, so a server that refuses repetitions is satisfied.
- The `nonce` and `created` properties do not show these values.
- A value that **you** set is sent with every request, and a server may refuse it.
- If a server rejects valid logins, check that the clock of the device is correct.

## Checked with

- The text form: a WCF service.
- The digest form: an independent implementation of the OASIS profile.

WS-Security user name cannot be combined with [XML signature](XML-Signature-and-Encryption).

---

**Next:** [Tokens and custom headers](Tokens-and-Custom-Headers)
