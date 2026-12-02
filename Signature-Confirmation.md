A signed reply proves who wrote it, not **which request** it answers.

- A reply carries a time stamp.
- The library accepts it from 5 minutes before its creation to 5 minutes after its expiry.
- In that time an attacker could send you again an older, valid reply.

**Signature confirmation** (WS-Security 1.1) closes this: the server repeats, signed, the signature of your request.

## Turn it on

```swift
import SOAPEngine

func callWithConfirmation(p12: String, password: String, serverCer: String) {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true
    soap.certificates = [
        SOAPEngine.Certificate(fileName: p12, password: password, type: .sign),
        SOAPEngine.Certificate(fileName: serverCer, type: .encryption)
    ]
    soap.requiresSignatureConfirmation = true
    soap.setParam("Anna", forKey: "value")

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.svc",
                    soapAction: "http://example.com/Encrypted")
}
```

## The server must support it

In WCF: message security version WS-Security 1.1 with `RequireSignatureConfirmation`. A reply from a service that does not send the confirmation is **refused**, so turn this on only for services that do.

## Notes

- It needs a certificate of type `.sign` or `.signAndEncryption`, or nothing is sent.
- Default: off.
- Unsigned errors are not tied to a request.
- A server that sends the confirmation unencrypted also shows the signature of your encrypted request; WCF encrypts it.

---

**Next:** [AES256 of single values](AES256-Values)
