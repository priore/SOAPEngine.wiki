SOAPEngine 2.0 is a rewrite in Swift. Most 1.x calls still compile, from Swift and Objective-C, as **deprecated** API whose message says what to use. But some behaviour changed, and a few things differ **without any compiler message**.

## Steps

1. Check the minimum versions: iOS 15, macOS 12, tvOS 15, watchOS 9.
2. [Replace CocoaPods or the framework](Migrating-from-CocoaPods) with the Swift package.
3. Build, and follow the [renamed and removed API](Migration-API-Changes), with the examples *before and now* for [requests and replies](Migration-Examples-Requests) and for [login, security and settings](Migration-Examples-Security-and-Settings).
4. Read the [behaviour changes](Migration-Behaviour-Changes) and **test every operation**.

## Check these first

- A **Swift delegate** must rename `soapEngine(_:didBeforeSending:)` to `soapEngine(_:didBeforeSendingURLRequest:)`, now with `URLRequest`. Otherwise it is never called.
- Callbacks arrive on a **background thread**.
- Closures, delegate and notifications are **all** called.
  - A closure no longer replaces the delegate.
  - Exception: `didReceiveResponse` of the delegate is not called when the `didResponseCode` closure is set.
  - Check that nothing runs twice.
- Do not call a **sync** request on the main thread.
- An operation may be [sent a second time](ASMX-Services) in one case.
  - Set `actionNamespaceSlash` correctly.

- The full list is also in [MIGRATION.md](https://github.com/priore/SOAPEngine/blob/beta/2.0/MIGRATION.md).
- The [1.x documentation](Version-1x-Documentation) stays available.

---

**Next:** [From CocoaPods to Swift Package Manager](Migrating-from-CocoaPods)
