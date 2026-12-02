**MTOM** is a SOAP standard to send files without turning them into text. The message is split into **parts**: the first is the XML, the others are the files. In the XML, a small element called `Include` says which part belongs there.

## When to use it

Use it **only if the service supports it** (in WCF, the Microsoft .NET services: a binding with MTOM message encoding; see [WCF-Services](WCF-Services) and the [Glossary](Glossary)). A file then travels as it is, without the extra third of Base64.

## What it looks like

```text
Content-Type: multipart/related; type="application/xop+xml"; …

------=_Part_…
Content-Type: application/xop+xml; charset=utf-8; type="text/xml"
Content-ID: <rootpart@tempuri.org>

<soap:Envelope …><soap:Body><Save xmlns="http://example.com/">
  <file><xop:Include href="cid:87ea4f55…" /></file>
</Save></soap:Body></soap:Envelope>
------=_Part_…
Content-Type: text/plain
Content-Transfer-Encoding: binary
Content-ID: <87ea4f55…>
Content-Disposition: attachment; filename="hello.txt"

hello
------=_Part_…--
```

The library writes and reads all of this.

## The two rules

1. Set `soap.enableMTOM = true`.
2. Send each file as a `SOAPEngine.MIME`.

> Without `enableMTOM`, or in REST mode, a request with a `MIME` value is **not sent**: `didFailed` receives *"A MIME attachment requires enableMTOM with a SOAP version: the request was not sent!"*

> Add attachments only as **parameters**. With a `MIME` value inside the SOAP `header` the request is not sent: *"A MIME value in the SOAP header is not supported: the request was not sent!"*

> Only a `SOAPEngine.MIME` value becomes an attachment. Attributes such as `encoding="binary"` do not turn a `Data` into one.

## Checked with

- MTOM was checked against WCF services, with SOAP 1.1 and SOAP 1.2.
- Other servers have not been tried.
- MTOM cannot be used together with [XML signature](XML-Signature-and-Encryption).

---

**Next:** [MTOM: send a file](MTOM-Send-a-File)
