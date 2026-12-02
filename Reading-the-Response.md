The reply of a service arrives as a **dictionary**: a group of values, each with a name. Here you learn how to take your data out of it.

## Example

```swift
import SOAPEngine

func loadBooks() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true

    soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, status) in
        // one item arrives as a dictionary, more items as an array: handle both
        let value = result?["Book"]
        let books = (value as? [[String: Any]]) ?? (value as? [String: Any]).map { [$0] } ?? []
        for book in books {
            print(book["Title"] as? String ?? "")
        }
    }

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetBooks")
}
```

## The shapes you can get

The service returns **a list**:

```text
["Book": [["Title": "First", "Pages": "100"], ["Title": "Second", "Pages": "200"]]]
```

The same list with **one item** is not an array:

```text
["Book": ["Title": "Only", "Pages": "1"]]
```

The service returns **one object**:

```text
["Title": "First", "Pages": "100"]
```

The service returns **a single value**: you get the whole body.

```text
["Body": ["SayHelloResponse": ["SayHelloResult": "Hello, Anna!"]]]
```

An **empty** result, such as a list with no items, also gives the whole body: for example `["Body": ["GetBooksResponse": ["GetBooksResult": ""]]]`.

## Rules

- **All values are text.** Convert them: `Int(book["Pages"] as? String ?? "")`.
- The order of the keys has no meaning.
- `keyPath` reads a nested value, ignoring capital letters: `result?.keyPath("Body.SayHelloResponse.SayHelloResult") as? String`.
- An element marked `xsi:nil="true"` arrives as an empty text.
- A one-way operation, whose reply has no content, gives `nil` and no error.

## Attributes

By default attributes are not returned. With `soap.retrievesAttributes = true` **every** element becomes a pair `value` and `attributes`:

```text
["Book": ["attributes": ["id": "7", "language": "en"],
          "Title": ["attributes": [:], "value": "First"],
          "Price": ["attributes": ["currency": "EUR"], "value": "9.50"], ...]]
```

---

**Next:** [Decode into your models](Decoding-into-Swift-Types)
