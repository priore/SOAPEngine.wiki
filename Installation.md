SOAPEngine 2.0 is installed with **Swift Package Manager**, which is part of Xcode. You do not need to install any other tool.

## In an Xcode project

1. Open your project and choose **File > Add Package Dependencies**.
2. In the search field enter `https://github.com/priore/SOAPEngine`.
3. As dependency rule choose **Exact Version** and enter `2.0.0-beta.1`.
4. Click **Add Package**, then add the `SOAPEngine` library to the target of your app.

Check that it works: add `import SOAPEngine` to one of your Swift files and build.

## In a Package.swift

```text
dependencies: [
    .package(url: "https://github.com/priore/SOAPEngine.git", exact: "2.0.0-beta.1")
],
targets: [
    .target(name: "MyTarget",
            dependencies: [.product(name: "SOAPEngine", package: "SOAPEngine")])
]
```

## Good to know

- **Requirements:** iOS 15, macOS 12, tvOS 15, watchOS 9 or later. Xcode 26 or later is needed (Swift 6.2). The library is built and tested with Xcode 27.2; older versions have not been tried.
- **Other packages:** SOAPEngine uses `Fuzi` (from the fork `priore/Fuzi`) and `HTMLSpecialCharacters`. Xcode downloads them for you.
- **CocoaPods:** 2.0 is not installed with CocoaPods. If your app uses the 1.x pod, remove it first and read [MIGRATION.md](https://github.com/priore/SOAPEngine/blob/beta/2.0/MIGRATION.md).
- **Sandboxed Mac apps** need the *Outgoing Connections (Client)* capability, otherwise no request leaves the app.

## Common problems

| Problem | What to do |
|---------|------------|
| Xcode reports a conflict about `Fuzi` | your app, or another package, also uses the original `Fuzi`. The two cannot be used together |
| `No such module 'SOAPEngine'` | check that the library was added to the target you are building |

---

**Next:** [Your First Request](Your-First-Request)
