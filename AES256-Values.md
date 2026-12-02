`encryptionPassword` encrypts **each parameter value** with AES-256 and decrypts the values of the reply. Both sides must use the same password and format. It does **not** replace HTTPS.

> **Order matters.** Set `encryptionPassword` **before** every `setParam`.
>
> - If a value was added before the password, **the request is not sent** and `didFailed` receives *"Set the encryptionPassword before the parameters: the request was not sent!"*
> - Set `encryptionMode` before the parameters too.
> - If the password or the mode **change** after a value was added, the request is not sent either: *"The encryption changed after the parameters were added: the request was not sent!"*

## Example

```swift
import SOAPEngine

func sendEncryptedValue(password: String) {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.encryptionPassword = password       // 1. BEFORE the parameters
    soap.setParam("secret", forKey: "value") // 2. sent encrypted, as Base64
    soap.requestURL("https://example.com/service.asmx", soapAction: "http://example.com/Save")
}
```

- This also stops a request when the only thing added before the password is one that is never encrypted, such as an attachment: add everything after the password.
- Code written for 1.x, which sets `encryptionType` to AES256 without a password, is not sent either.

## The format, for the server side

| | |
|--|--|
| Algorithm | AES, 256-bit key, PKCS7 padding |
| Key | SHA-256 of the password (UTF-8) |
| `.ecb` (default, same as 1.x) | Base64 of the encrypted bytes |
| `.cbc` | Base64 of a random 16-byte IV followed by the encrypted bytes |

```swift
import SOAPEngine

func useCBC(password: String) {
    let soap = SOAPEngine()
    soap.encryptionMode = .cbc
    soap.encryptionPassword = password
}
```

## Weak points

- **ECB** gives equal results for equal values, which reveals patterns. A boolean has only two possible results, so its value can be guessed.
- The key is a plain SHA-256 of the password, with no salt and no repetition: someone who captures values can try many passwords quickly. Use a long random password.
- Neither mode protects against changes: someone could alter a value.
- A password in the code of an app can be read.

## Not encrypted

These are not encrypted:

- Attributes.
- A SOAP header or parameters that **you give as ready XML text** (the values of a header dictionary are encrypted).
- MTOM attachments.

With a password set, **every value of the reply is decrypted**:

- A value that cannot be decrypted comes back empty.
- A boolean is encrypted as `1` or `0`.

---

**Next:** [Services you do not trust: limits](Limits-for-Untrusted-Services)
