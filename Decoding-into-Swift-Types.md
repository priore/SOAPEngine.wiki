Instead of reading a dictionary key by key, you can ask for your own type. It must be `Decodable`, the Swift protocol also used to read JSON.

## Example

```swift
import SOAPEngine

nonisolated struct Shelf: Decodable, Sendable {
    let Book: [Item]?              // same names as in the reply; missing in an empty list

    nonisolated struct Item: Decodable, Sendable {
        let Title: String
        let Pages: String          // every value of a reply is text
    }
}

func loadShelf() {
    let soap = SOAPEngine()
    soap.actionNamespaceSlash = true

    soap.didComplete { @Sendable (shelf: Shelf?, status) in
        for book in shelf?.Book ?? [] {
            print(book.Title, Int(book.Pages) ?? 0)
        }
    }

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/GetBooks")
}
```

- The type you write in the closure (`Shelf?`) is the one you receive.
- `nonisolated` lets the library decode the model on its background thread, also in projects with *main actor by default*.
  - If an older compiler rejects it, remove it.

## Three traps

**1. Numbers and booleans are text.** `let Pages: Int` fails with *"The data couldn’t be read because it isn’t in the correct format."* Declare them as `String` and convert.

**2. A list with one item is not a list.** `let Book: [Item]` fails when the service returns one book. This type accepts both:

```swift
/// A list that also accepts a single item.
nonisolated struct OneOrMany<Element: Decodable & Sendable>: Decodable, Sendable {
    let items: [Element]

    init(from decoder: Decoder) throws {
        // is it a list? then decode it as a list, so that an error inside it is reported as it is
        if (try? decoder.unkeyedContainer()) != nil {
            items = try [Element](from: decoder)
        } else {
            items = [try Element(from: decoder)]
        }
    }
}

nonisolated struct SafeShelf: Decodable, Sendable {
    let Book: OneOrMany<Item>?

    nonisolated struct Item: Decodable, Sendable {
        let Title: String
    }
}
```

**3. An empty list has no items.** When the result is empty the library gives the [whole body](Reading-the-Response), where `Book` is not found. Declare the list as optional, as above.

## Swift names of your choice

Use `CodingKeys`, as for JSON:

```swift
nonisolated struct Account: Decodable, Sendable {
    let title: String

    enum CodingKeys: String, CodingKey {
        case title = "Title"
    }
}
```

## When decoding fails

- `didFailed` is called, and `didComplete` is not.
- The decoder sees the same structure as the dictionary: print it first, see [Reading the response](Reading-the-Response).

---

**Next:** [Choose what to read with xPath](Selecting-Data-with-XPath)
