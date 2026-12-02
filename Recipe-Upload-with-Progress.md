Send a file and show how much has been sent, with a button to cancel.

## Code

```swift
import SwiftUI
import SOAPEngine

@MainActor
final class Uploader: ObservableObject {
    @Published var fraction = 0.0
    @Published var message = ""
    @Published var isBusy = false
    private let soap = SOAPEngine()

    func upload(_ content: Data) {
        fraction = 0
        message = ""
        isBusy = true
        soap.actionNamespaceSlash = true
        soap.setParam(content, forKey: "content")

        soap.didSendedProgress { @Sendable [weak self] progress in
            let value = progress.fractionCompleted
            Task { @MainActor in self?.fraction = value }
        }

        soap.didComplete { @Sendable [weak self] (_: SOAPEngine.Dictionary?, _) in
            Task { @MainActor in self?.finish("Done") }
        }

        soap.didFailed { @Sendable [weak self] _, error in
            let text = error?.localizedDescription ?? "Error"
            Task { @MainActor in self?.finish(text) }
        }

        soap.requestURL("https://example.com/service.asmx",
                        soapAction: "http://example.com/Upload")
    }

    func cancel() {
        soap.cancel()              // the request reports nothing more
        fraction = 0
        finish("Cancelled")
    }

    private func finish(_ text: String) {
        message = text
        isBusy = false
    }
}

struct UploadView: View {
    @StateObject private var uploader = Uploader()
    let content: Data

    var body: some View {
        VStack {
            ProgressView(value: uploader.fraction)
            Text(uploader.message)
            Button("Upload") { uploader.upload(content) }
                .disabled(uploader.isBusy)          // one upload at a time
            Button("Cancel") { uploader.cancel() }
                .disabled(!uploader.isBusy)
        }
        .padding()
    }
}
```

## Notes

- `100 %` means "sent", not "saved": wait for `didComplete`.
- For large files, if the service supports it, use [MTOM](MTOM-Send-a-File).
- iOS may suspend an app in the background: this library does not use background transfers.

---

**Next:** [It does not work: checklist](Troubleshooting)
