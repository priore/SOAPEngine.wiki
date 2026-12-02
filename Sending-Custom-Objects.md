You can pass your own structs, classes and enums. Each property becomes an element with the same name, **in the order in which you declare it**. This is the easiest way to follow the order that a service expects.

## Example

```swift
import SOAPEngine

struct Author {
    let name: String
    let born: Int
}

struct Book {
    let title: String
    let pages: Int
    let author: Author
    let tags: [String]
    let note: String?      // nil: not sent
}

func prepareBook() {
    let soap = SOAPEngine()
    let book = Book(title: "T", pages: 10,
                    author: Author(name: "A", born: 1990),
                    tags: ["x", "y"], note: nil)
    soap.setParam(book, forKey: "book")
}
```

```xml
<book>
  <title>T</title>
  <pages>10</pages>
  <author><name>A</name><born>1990</born></author>
  <tags><string>x</string><string>y</string></tags>
</book>
```

No protocol is needed: `Codable` and `NSObject` are not required.

## A list of objects

Without `subKeyName`, each item takes the name of its type:

```xml
<authors>
  <Author>
    <name>A</name>
    <born>1</born>
  </Author>
  <Author>
    <name>B</name>
    <born>2</born>
  </Author>
</authors>
```

With `soap.setParam(authors, forKey: "authors", subKeyName: "writer")` the items are named `writer`.

## Good to know

- **Always give a `forKey`.** Without it the element of a single object is named `input`.
- **Classes** work like structs:
  - properties of the parent class come first
  - a property that points back to an object already being written is left out, so cycles do not loop
- **`NSObject` subclasses** work too (checked with an `@objcMembers` class): their properties are sent.
- **Type names with a prefix** (`ABCAuthor`) used as element names can be renamed: set `prefixObjectName = "ABC"` and `replacePrefixObjectName = ""` before the parameters.
- **Property names** are used exactly: if the service wants `Title`, call the property `Title`.

## Leave properties out

**Every stored property is sent, the private ones too.**

- To leave some out, adopt `SOAPExcludedParamsProtocol` and list their names in `excludedParams`.
- It works for structs and Swift classes, also nested in other values.

```swift
import SOAPEngine

struct Login: SOAPExcludedParamsProtocol {
    var user = "anna"
    private var sessionToken = "not for the server"
    var excludedParams: [String] { ["sessionToken"] }
}

func sendLogin() {
    let soap = SOAPEngine()
    soap.setParam(Login(), forKey: "login")   // <login><user>anna</user></login>
}
```

- A tuple, or an `enum` with associated values (`Result` too), is sent as its description, which shows every property.
  - When it holds a type with one of these protocols, **the request is not sent** and you get an error.
- An Objective-C class sends its declared properties only; to leave some of them out, adopt `SOAPExcludedParamsObjCProtocol`.

---

**Next:** [XML attributes](XML-Attributes)
