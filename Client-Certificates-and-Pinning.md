A certificate can identify **your app** to the server (client certificate), or let your app accept **only one server certificate** (pinning).

## Client certificate

You need a `.p12` (or `.pfx`) file with the private key, and its password.

```swift
import SOAPEngine

func useClientCertificate(path: String, password: String) {
    let soap = SOAPEngine()
    soap.certificates = [
        SOAPEngine.Certificate(fileName: path, password: password, type: .default)
    ]
}
```

The other certificates of the chain of the `.p12` (the intermediate ones, and the root when the chain holds it) are sent with your certificate: include the intermediate ones when the server knows only the root authority.

**Be careful:**

- Passwords are given only to the server of your request, but this certificate is given to **any server that asks for a client certificate**, including another host reached through a redirect.
- With `selfSigned = true` and no pin, that can be anyone.
- A `.default` certificate without password uses `authorization.password`.
- Before macOS 15 (iOS 18, tvOS 18, watchOS 11), reading a `.p12` on macOS may add its private key and certificates to the keychain of the user.

> A `.p12` file shipped inside an app can be extracted by anyone who has the app, and its password found in the code. Deliver each user's certificate in a protected way, not in the app bundle.

## Pinning

With pinning, the server must show **exactly** the certificate that you give, in DER format (`.cer`).

```swift
import SOAPEngine

func pinServer() {
    let soap = SOAPEngine()
    // "server.cer" is a file of your app: if it is missing, every connection is refused
    soap.certificates = [SOAPEngine.Certificate(fileName: "server.cer", type: .pinning)]
    // only for a self-signed server, and always together with the pin above:
    // soap.selfSigned = true
}
```

- Give the name of the file directly, as above.
- Do not skip the certificate when the file is not found: without a pin the protection is gone.

To convert a PEM certificate to DER:

```text
openssl x509 -in server.pem -outform der -out server.cer
```

## Rules of pinning

- The system must trust the certificate too, unless `selfSigned = true`. In that case **only the pin counts**: host name and expiry dates are not checked. This is the way to pin a self-signed server.
- Only the first `.pinning` certificate counts.
- When the server renews its certificate, your app needs the new file: plan an update **before** it expires.
- Pinning does nothing for an `http` address.
- If you add a `.pinning` certificate whose file cannot be read, the connection is **refused**, also with `selfSigned = true`.
  - A file in PEM format does not match, so it is refused too.
  - But if your code never adds the `.pinning` certificate and sets `selfSigned = true`, **any server is accepted**: set the two together.

`fileName` can be the name of a file of the main bundle or a full path.

---

**Next:** [Sign and encrypt messages](XML-Signature-and-Encryption)
