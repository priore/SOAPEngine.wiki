**Authentication** is how the service knows who you are. Ask who runs the service which kind it uses, then follow the matching page.

| The service asks for | What to do | Page |
|----------------------|------------|------|
| a user name and password, asked by the **web server** (a login window in the browser) | set `username` and `password` | [Basic and Digest](Basic-and-Digest) |
| a **Windows** login (Integrated Authentication) | set `username` and `password` | [NTLM](NTLM) |
| a user name and password **inside the SOAP header** (WS-Security) | `.wssSecurityText` or `.wssSecurity` | [WS-Security user name](WS-Security-Username) |
| a **token** (`Authorization: Bearer …`) | `.token` | [Tokens and custom headers](Tokens-and-Custom-Headers) |
| an API key or another header | add it yourself | [Tokens and custom headers](Tokens-and-Custom-Headers) |
| a client **certificate** | `certificates` | [Client certificates](Client-Certificates-and-Pinning) |
| **signed** messages | `certificates` | [Sign and encrypt](XML-Signature-and-Encryption) |

## The `authorization` object

```swift
import SOAPEngine

func prepareLogin(username: String, password: String) {
    let soap = SOAPEngine()
    soap.authorization.username = username
    soap.authorization.password = password
    // soap.authorization.type = .none (default): the login is sent only when the server asks for it
}
```

## All the types

| `type` | What is added to each request |
|--------|-------------------------------|
| `.none` (default) | nothing; a login asked by the server is answered |
| `.basic` | `Authorization: Basic …` HTTP header |
| `.basicAuth` | a `BasicAuth` element in the SOAP header |
| `.digest`, `.digest_RCF2617` | `Authorization: Digest …` HTTP header |
| `.wssSecurityText`, `.wssSecurity` | a WS-Security user name token in the SOAP header |
| `.token` | `Authorization: Bearer <token>` |
| `.custom` | your [`header`](Custom-Header-and-Envelope) in the SOAP header |
| `.paypal` | the credentials header of the PayPal SOAP API (not tried against PayPal) |

In [REST mode](REST-Mode) there is no SOAP message: `.basicAuth`, `.wssSecurity`, `.wssSecurityText`, `.paypal`, and `.custom` with a `header`, cannot be sent: **the request is not sent** and you get an error. Use `.basic`, `.digest`, `.digest_RCF2617`, `.token` or your own HTTP header.

## Keep passwords safe

Do not write real passwords in your code or in files shipped with the app: anyone who has the app can read them. Ask the user, and keep them in the **Keychain**. Use `https`.

---

**Next:** [Basic and Digest](Basic-and-Digest)
