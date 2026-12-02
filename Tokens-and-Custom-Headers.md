Many modern services want a **token**, obtained from a login, or an **API key**, in an HTTP header.

## Bearer token

```swift
import SOAPEngine

func callWithToken(_ token: String) {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.authorization = SOAPEngine.AuthorizationType(token: token)

    soap.didComplete { @Sendable (r: SOAPEngine.Dictionary?, _) in
        print(r ?? [:])
    }

    soap.didFailed { @Sendable status, error in
        if status == 401 { print("the token is missing or expired") }
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetProfile")
}
```

This adds the HTTP header `Authorization: Bearer <token>` to **every request, whatever the address**.

- Use only `https`: over `http` anyone on the network can read the token and use it.
- A redirect that drops the body (301, 302 or 303 after a POST) may go to another host, port or scheme (not from `http` to `https` on the same host).
  - In that case only the headers `Accept`, `Accept-Encoding`, `Accept-Language`, `User-Agent` and `MIME-Version` go with it.
  - The token stays behind.

The library does not obtain or renew tokens: get them with your login service. See the recipe [Log in, then call with a token](Recipe-Login-then-Call-with-a-Token).

## Any HTTP header

```swift
import Foundation
import SOAPEngine

func callWithAPIKey(_ key: String) {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true

    soap.didBeforeSendingURLRequest { @Sendable request in
        var changed = request
        changed?.setValue(key, forHTTPHeaderField: "X-API-Key")
        return changed
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetBook")
}
```

The header is added by your code to every address that you call: use it only for the addresses that should receive it.

- A redirect that drops the body (301, 302 or 303 after a POST) may go to another host, port or scheme (not from `http` to `https` on the same host).
  - In that case only the headers `Accept`, `Accept-Encoding`, `Accept-Language`, `User-Agent` and `MIME-Version` go with it.
  - Your headers and cookies stay behind.

## A header inside the SOAP message

See [Custom SOAP header](Custom-Header-and-Envelope).

---

**Next:** [HTTPS and self-signed certificates](HTTPS-and-Self-Signed-Certificates)
