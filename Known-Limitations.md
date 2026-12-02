What has not been tried, and what does not work as you might expect, in `2.0.0-beta.1`.

## Checked only partly

- Terms such as WCF (Microsoft .NET services), OASIS, ECB and CBC are in the [Glossary](Glossary).
- tvOS and watchOS: only the builds.
- XML signature and encryption: WCF and SOAP 1.1 only. It has not been reviewed by independent security experts.
- MTOM, NTLM and the WS-Security user name with the password in clear: WCF services only.
- WS-Security user name with a digest: an independent implementation of the OASIS profile only.
- Basic and Digest: Apache HTTP Server only.
- The PayPal authorization: not tried against PayPal.

## Behaviour to know

- SOAP 1.2 is sent as `text/xml`.
- In REST mode a request with an [authorization](Authentication) that uses the SOAP header is not sent: you get an error.
- `SOAPEngine.MIME(data:)` guesses the [type](MTOM-Several-Files-and-Content-Types) from the first bytes only.

## Security

- No size limit on replies unless you set [`maximumReplySize`](Limits-for-Untrusted-Services). The whole reply is held in memory.
- Many namespace declarations on nested elements can make reading slow.
- A signed reply is not tied to its request without [signature confirmation](Signature-Confirmation).
- Neither AES values (ECB or CBC) nor the AES-CBC of XML encryption detect changes.
- In XML encryption data is decrypted before the signature is checked: do not repeat automatically a request whose reply cannot be verified.
- AES values use ECB by default.
- Signed replies with very large texts, around 10 MB or more, are refused (the exact threshold has not been measured).
- With signature, only Body and time stamp are signed.

## One engine, several requests

- Getters show the latest request, not necessarily the one of the current callback.
- Engine settings are not protected against changes from several threads.
- `cancel` does not stop an event already being delivered.
- See [Several requests](Multiple-Requests-and-Cancel).

---

**Next:** [Glossary](Glossary)
