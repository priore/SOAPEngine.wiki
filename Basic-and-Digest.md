**Basic** and **Digest** are two standard ways for a web server to ask for a user name and password.

## The usual way: answer the server

Give the login. When the server asks for it, the library answers.

```swift
import SOAPEngine

func callProtected(username: String, password: String) {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.authorization.username = username
    soap.authorization.password = password

    soap.didFailed { @Sendable status, error in
        // 135: the server asked and refused the login; 401: no login was given to it
        print(status == 135 || status == 401 ? "login refused" : error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetBook")
}
```

## When the login is wrong

- If the server asks and refuses the login that you gave, `didFailed` receives status **135**, *"Could not authenticate you!"*.
- If no login was given to the server (no user name, or a question that the library does not answer), you receive its **401**.

## Where the password goes

- Only to the **host, port and scheme** of your request, or to the same host after a redirect from `http` to `https`.
- A **Basic** question is answered **only over `https`**.
- Digest and NTLM are answered over `http` too, where an attacker on the network can capture the answer. Use `https`.
- With `selfSigned = true` **and no [pinned certificate](Client-Certificates-and-Pinning)**, the certificate is not checked: then any server can receive the password.
- Passwords saved in the system (`URLCredentialStorage`) are not used.

## Send Basic at once

Some servers do not ask: they expect the header immediately.

```swift
import SOAPEngine

func prepareBasic() {
    let soap = SOAPEngine()
    soap.authorization = SOAPEngine.AuthorizationType(username: "my-username",
                                                      password: "my-password")
    // type .basic: sends "Authorization: Basic …" on EVERY request, also over http
}
```

- `.basic` writes the header whatever the address: use it only with `https`.
- `.basicAuth` is different: it writes the login **inside the SOAP header**, for old services that ask for it.

## Digest at once

To send the Digest header before the server asks, you need the values of the server:

```swift
import SOAPEngine

func prepareDigest() {
    let soap = SOAPEngine()
    soap.authorization.type = .digest_RCF2617       // or .digest (older form)
    soap.authorization.username = "my-username"
    soap.authorization.password = "my-password"
    soap.authorization.realm = "my-realm"           // from the server
    soap.authorization.nonce = "nonce-of-the-server"
    soap.authorization.opaque = "opaque-of-the-server"
}
```

Without them the first request is refused, and the question of the server is then answered.

- A `nonce` that you set is sent with every request.
  - With `.digest_RCF2617` and a `qop`, `count` goes up with each one.
  - Another `nonce` restarts it from 1.
- The header is written again after the before-sending hooks, so it matches a method, address or body that they change.
  - A header that a hook replaces or removes stays as it is.
- With `qop` `auth-int` and a body that a hook gives as a stream, no header is sent: the question of the server is answered instead.
- A delegate or hook sees the header written before its own changes.

## Checked with

Basic and Digest answers were checked against an Apache server. `md5-sess` and `auth-int` have not been tried on a server.

---

**Next:** [NTLM](NTLM)
