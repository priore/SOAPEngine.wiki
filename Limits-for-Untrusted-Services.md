A hostile or broken server can answer with data that makes your app use a lot of memory or time. If you call services that you do not control, set limits. A WSDL is the document that describes a service: see [Reading-a-WSDL](Reading-a-WSDL).

## Example

```swift
import SOAPEngine

func prepareLimits() {
    let soap = SOAPEngine()
    soap.maximumReplySize = 5_000_000   // bytes, after decompression; default 0 = no limit
    soap.maximumAttributes = 200        // per XML element; default 1000
    soap.requestTimeout = 30
}
```

## `maximumReplySize`

- The transfer stops as soon as the reply, or a WSDL, is longer, and the request fails (code -1103).
- **By default there is no limit.**
- Set it above the largest attachment you expect.

## `maximumAttributes`

The XML reader of the system takes much longer when an element has very many attributes. A reply or WSDL with more is refused **before** it is read (code -1017, *"The XML is refused…"*).

While the check is on, these are refused too:

- a document type other than a plain one (even written inside a comment or CDATA)
- a non-standard XML declaration
- any encoding that is not UTF-8, UTF-16 or one of a fixed list compatible with ASCII (UTF-7 and EBCDIC are refused)
- decrypted content that is not UTF-8

The value zero:

- `0` removes all these checks, the one on the document type too.
- **Do not set `0` for services that you do not control.**
- For the reply to a signed request, `0` removes only the limit on the attributes.

## What these limits do not cover

- Many namespace declarations repeated on deeply **nested** elements can still make reading slow, even within the limit of attributes.
- Only `maximumReplySize` bounds it.

---

**Next:** [Log in, then call with a token](Recipe-Login-then-Call-with-a-Token)
