Besides SOAP, the library can call **plain XML services** over HTTP, often called REST. There is no envelope: you send XML and receive XML. For JSON services use `URLSession` instead.

## GET

Put the values **inside one root parameter**. Its children become the query of the address; the root name is not sent.

```swift
import SOAPEngine

func search() {
    let soap = SOAPEngine()
    soap.version = .rest
    soap.restMethod = .get
    soap.setParam(["author": "A B", "page": 1], forKey: "query")

    soap.didComplete { @Sendable (r: SOAPEngine.Dictionary?, _) in
        print(r ?? [:])
    }

    soap.requestURL("https://example.com/api/books",
                    soapAction: "books")
}
```

This sends `GET https://example.com/api/books?author=A%20B&page=1`.

- Only the first level is used.
- Without a root element the request fails with *"Attention, no parameters inside a root element!"*.

## POST, PUT, DELETE

The parameters are sent as the XML body, with `Content-Type: text/xml; charset=utf-8` (the charset is that of `encoding`). If the server wants another one, set it:

```swift
import SOAPEngine

func create() {
    let soap = SOAPEngine()
    soap.version = .rest
    soap.restMethod = .post             // or .put, .delete
    soap.setParam(["title": "T"], forKey: "book")

    soap.didBeforeSendingURLRequest { @Sendable request in
        var changed = request
        changed?.setValue("application/xml; charset=utf-8", forHTTPHeaderField: "Content-Type")
        return changed
    }

    soap.didComplete { @Sendable (r: SOAPEngine.Dictionary?, _) in
        print(r ?? [:])
    }

    soap.requestURL("https://example.com/api/books",
                    soapAction: "books")
}
```

The body is `<book><title>T</title></book>`.

## Good to know

- `soapAction` is required by the method, but in REST mode no `SOAPAction` header is sent.
- Logins that travel in the SOAP header, such as WS-Security or `.custom`, are not sent: the request is refused and `didFailed` receives an error. See [Authentication](Authentication).
- The result is the whole reply, with its root element: `["books": ["Book": [...]]]`.
- The reply must be XML.
- XML signature cannot be used.

---

**Next:** [Which authentication do I need](Authentication)
