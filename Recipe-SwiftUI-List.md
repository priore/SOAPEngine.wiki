A screen that loads books from a service and shows them in a list, with a loading indicator and an error message.

## Model

```swift
import SwiftUI
import SOAPEngine

nonisolated struct Shelf: Decodable, Sendable {
    let Book: [Item]?      // missing when the list is empty

    nonisolated struct Item: Decodable, Sendable {
        let Title: String
        let Pages: String
    }
}

@MainActor
final class ShelfModel: ObservableObject {
    @Published var books: [Shelf.Item] = []
    @Published var message: String? = "Loading…"

    func load() {
        let soap = SOAPEngine()
        soap.actionNamespaceSlash = true

        soap.didComplete { @Sendable [weak self] (shelf: Shelf?, _) in
            Task { @MainActor in                      // back to the main thread
                self?.books = shelf?.Book ?? []
                self?.message = nil
            }
        }

        soap.didFailed { @Sendable [weak self] _, error in
            let text = error?.localizedDescription ?? "Error"
            Task { @MainActor in self?.message = text }
        }

        soap.requestURL("https://example.com/service.asmx",
                        soapAction: "http://example.com/GetBooks")
    }
}

struct ShelfView: View {
    @StateObject private var model = ShelfModel()

    var body: some View {
        List {
            if let message = model.message {
                Text(message)
            }
            ForEach(model.books.indices, id: \.self) { index in
                HStack {
                    Text(model.books[index].Title)
                    Spacer()
                    Text(model.books[index].Pages)
                }
            }
        }
        .onAppear { model.load() }
    }
}
```

## Notes

- With **no** books `Book` is missing, so it is optional: the list stays empty.
- With **one** book, `[Item]` fails to decode: use the `OneOrMany` type of [Decoding](Decoding-into-Swift-Types).
- To cancel when the screen closes, use the [`async` version](Using-SOAPEngine-with-SwiftUI-and-Async-Await) with `.task`.

---

**Next:** [Upload with a progress bar](Recipe-Upload-with-Progress)
