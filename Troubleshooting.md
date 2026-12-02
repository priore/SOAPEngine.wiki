Follow these steps in order. First [look at the request and the reply](Inspecting-Requests-and-Replies): most problems are visible there.

## 1. Nothing happens

- Did you set `didFailed`? Without it errors pass unnoticed.
- Was the request cancelled? Then no closure is called.
- A delegate method never called: check [its spelling](Using-the-Delegate), and keep the delegate object alive.
- A command line program ends before the reply arrives: keep it running.

## 2. The request does not leave

| Message | Look at |
|---------|---------|
| `…is not a valid XML name: the request was not sent!` | a parameter name |
| `A value holds a character that XML does not allow…` | control characters in a value |
| `…cannot be written with this encoding…` | `encoding` |
| `AES256 encryption requires an encryptionPassword…` or `Set the encryptionPassword before the parameters…` | [AES256](AES256-Values) |
| `A MIME attachment requires enableMTOM with a SOAP version…` | [MTOM](MTOM-Attachments) |
| `XML encryption requires also a certificate of type .sign…` | [certificates](XML-Signature-and-Encryption) |
| `Invalid type of url!` | the address |

## 3. The connection fails

- *App Transport Security*: see [HTTPS](HTTPS-and-Self-Signed-Certificates).
- Mac app with sandbox: *Outgoing Connections* capability.
- Certificate refused: [self-signed or pinned certificate](Client-Certificates-and-Pinning).

## 4. The server refuses

| Status | Look at |
|--------|---------|
| 135 or 401 | [authentication](Authentication): 135 means that the login was refused |
| 404 | the address, without `?wsdl` |
| 415 | `Content-Type`: [SOAP version](SOAP-Versions), [REST](REST-Mode) |
| 500 with a message | it is a [SOAP fault](Handling-Errors): read the message |

## 5. The service ignores the values

- Namespace: try `actionNamespaceSlash`, or [`version_wcf_1_1`](WCF-Services).
- Exact names and **order** of parameters.
- Dates: [format](Dates-and-Empty-Values).
- A custom header needs [`authorization.type = .custom`](Custom-Header-and-Envelope).

## 6. The result is not what you expect

- One item is not an array; all values are text: [Reading](Reading-the-Response).
- You get the whole body: your [`xPath`](Selecting-Data-with-XPath) matched nothing.
- Attachments: [MTOM](MTOM-Receive-Files).

---

**Next:** [See the request and the reply](Inspecting-Requests-and-Replies)
