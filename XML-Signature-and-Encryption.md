With **XML signature** the server can check that the message is yours and was not changed. With **XML encryption** the content of the message is readable only by the server. This is *message security*, in addition to HTTPS.

## What you need

| File | Meaning |
|------|---------|
| your `.p12` | your certificate with its private key, to sign |
| the server's `.cer` (DER) | to verify its replies, and to encrypt for it |

RSA keys are required.

## Sign and encrypt

```swift
import SOAPEngine

func callSignedAndEncrypted(p12: String, password: String, serverCer: String) {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.certificates = [
        SOAPEngine.Certificate(fileName: p12, password: password, type: .sign),
        SOAPEngine.Certificate(fileName: serverCer, type: .encryption)
    ]
    soap.setParam("Anna", forKey: "value")

    soap.didComplete { @Sendable (r: SOAPEngine.Dictionary?, _) in
        print(r ?? [:])
    }

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.svc",
                    soapAction: "http://example.com/Encrypted")
}
```

To **sign only**, use `.verification` instead of `.encryption`.

## Certificate types

| Types | Request |
|-------|---------|
| `.sign` + `.verification` | signed |
| `.sign` + `.encryption` | signed and encrypted |
| `.signAndEncryption` alone | one certificate shared with the server does everything |

A signed request **needs** the certificate of the server, or it is not sent. With one shared certificate, whoever has the key can forge replies: prefer two.

## What is protected

- Only the **Body** and a time stamp are signed.
- The SOAP header, the HTTP headers and `SOAPAction` are not.

## Replies

- A reply is accepted only if its signature is valid.
- The reply to an encrypted request must be encrypted.
- Only its Body is read.

Server errors are often unsigned:

- With HTTP status 400 or more such an error is reported with a generic message.
- The text sent is in `userInfo`, under `SOAPEngine.unverifiedFaultStringKey`: **anyone could have written it**, so do not show it as a message of the server.
- It is cut to at most 1000 Unicode scalars.

The hooks that run before parsing receive the reply **before** it is verified.

- Do not repeat automatically, in a loop, a request whose reply cannot be verified.
  - The encryption (AES-CBC) does not detect changes.
  - Data is decrypted before the signature is checked.
  - So the time a refusal takes could help an attacker who sends many altered replies.

A valid earlier reply could be sent again to you for some minutes: see [Bind a reply to its request](Signature-Confirmation).

## Which servers

Format (the WCF default):

- WS-Security with X.509 certificates
- RSA-SHA256 signature
- AES-256-CBC data encryption with RSA-OAEP
- signature before encryption and encrypted signature

Limits:

- **Checked with WCF only, SOAP 1.1 only.**
- The security of this code has been reviewed by an AI only: see [Known limitations](Known-Limitations).
- Secure conversation and derived keys are not supported.
- Not possible together with REST, MTOM or WS-Security user name.
- Before macOS 15 (iOS 18, tvOS 18, watchOS 11), reading a `.p12` may add its private key to the user's keychain.

For services that you do not trust, also set [limits](Limits-for-Untrusted-Services).

---

**Next:** [Bind a reply to its request](Signature-Confirmation)
