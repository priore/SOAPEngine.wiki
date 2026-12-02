Types for credentials, certificates and encryption. To choose a method, read [Authentication](Authentication).

## `SOAPEngine.AuthorizationType`

### Initializers

```text
init()
init(token: String)
init(username: String, password: String)
init(username: String, password: String, authorization: SOAPEngine.Authorization)
init(username: String, password: String, realm: String?)
init(username: String, password: String, email: String, signature: String? = nil)
```

They create, in order:

- no authentication
- a Bearer token
- Basic
- the type you choose
- Digest
- PayPal

### Properties

| Property | Type | Description | Example value |
|----------|------|-------------|---------------|
| `type` | `Authorization` | Method, `.none` by default | `.basic` |
| `username` | `String?` | User name; also used when the server asks for a password | `"user"` |
| `password` | `String?` | Password; also opens a client certificate without its own | `"secret"` |
| `realm` | `String?` | Digest realm | `"example.com"` |
| `algorithm` | `String` | Digest RFC 2617 algorithm, default `MD5` | `"MD5-sess"` |
| `opaque` | `String?` | Digest `opaque` of the server | `"5ccc069c403ebaf9"` |
| `method` | `String` | Digest method; if you do not set it, that of the request | `"POST"` |
| `qop` | `String` | Quality of protection, default `auth` | `"auth,auth-int"` |
| `count` | `Int` | Counter of `.digest_RCF2617`, default `1`; with a `nonce` that you set it goes up with each request that uses a quality of protection (`auth` or `auth-int`) and restarts with another `nonce`; a request with a new nonce of its own sends 1 | `1` |
| `nonce` | `String` | Digest and WS-Security nonce. If you do not set it, each request has a new one | `"a1b2c3d4e5f60718"` |
| `created` | `String` | WS-Security creation date. If you do not set it, the current time | `"2026-01-31T10:20:30.123Z"` |
| `email` | `String?` | PayPal account e-mail | `"seller@example.com"` |
| `signature` | `String?` | PayPal API signature | `"api_signature"` |
| `token` | `String?` | Token sent as `Authorization: Bearer` | `"eyJhbGciOi..."` |

## `SOAPEngine.Certificate`

```text
init(fileName: String, type: SOAPEngine.CertificateType = .default)
init(fileName: String, password: String, type: SOAPEngine.CertificateType = .default)
```

| Property | Type | Description | Example value |
|----------|------|-------------|---------------|
| `fileName` | `String?` | Name of a file in the main bundle, or a full path | `"client.p12"` |
| `password` | `String?` | Password of the file, if needed | `"secret"` |
| `type` | `CertificateType` | What it is used for: see [Enumerations](API-Enums) | `.sign` |

How to combine them: [Sign and encrypt messages](XML-Signature-and-Encryption) and [Client certificates and pinning](Client-Certificates-and-Pinning).

## Encryption of values

`encryptionPassword` and `encryptionMode` are properties of the engine: see [AES256 of single values](AES256-Values).

## Example

```swift
import SOAPEngine

func secure() {
    let soap = SOAPEngine()
    soap.authorization = SOAPEngine.AuthorizationType(username: "user", password: "secret",
                                                      authorization: .wssSecurity)
    soap.certificates = [SOAPEngine.Certificate(fileName: "server.cer", type: .pinning)]
}
```

---

**Next:** [Models and errors](API-Models-and-Errors)
