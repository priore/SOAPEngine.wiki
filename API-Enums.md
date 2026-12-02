All the enumerations. They are all inside `SOAPEngine`.

## `Version`

| Case | Description |
|------|-------------|
| `version_1_1` | SOAP 1.1 (default) |
| `version_1_2` | SOAP 1.2 |
| `version_wcf_1_1` | SOAP 1.1 for WCF `basicHttpBinding` |
| `rest` | REST with XML |

## `Authorization`

| Case | Description |
|------|-------------|
| `none` | No authentication (default) |
| `basic` | Basic, in the HTTP header |
| `basicAuth` | Basic, in the SOAP header |
| `digest` | Digest without quality of protection |
| `digest_RCF2617` | Digest RFC 2617 |
| `wssSecurity` | WS-Security user name with password digest |
| `wssSecurityText` | WS-Security user name with plain text password |
| `custom` | Your `header` |
| `paypal` | PayPal |
| `token` | Bearer token |

## `CertificateType`

| Case | Description |
|------|-------------|
| `default` | Client certificate (p12) for the connection |
| `pinning` | The server must present this certificate (CER, DER) |
| `encryption` | Certificate of the server, to encrypt the message |
| `sign` | Your certificate, to sign the message |
| `signAndEncryption` | One certificate shared with the server that does both |
| `verification` | Certificate of the server that verifies the replies |

## `HTTPMethod`

Used by `restMethod` in REST mode. The text sent is the name in capital letters.

| Case | Sent as |
|------|---------|
| `connect` | `CONNECT` |
| `delete` | `DELETE` |
| `get` | `GET`: the parameters go in the address |
| `head` | `HEAD` |
| `options` | `OPTIONS` |
| `post` | `POST` (default) |
| `put` | `PUT` |
| `trace` | `TRACE` |

## `EncryptionMode`

| Case | Description |
|------|-------------|
| `ecb` | Format of version 1.x (default): equal values give equal results |
| `cbc` | A random IV before each value: the service must expect it |

## `RequestEvent`

See [Models and errors](API-Models-and-Errors).

---

**Next:** [Dictionary helpers](API-Dictionary-Helpers)
