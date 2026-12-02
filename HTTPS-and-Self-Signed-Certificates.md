With **HTTPS** the connection is encrypted and your app checks that it speaks with the right server. Use it for every real service. There is nothing to configure: give an `https://` address.

## Certificates that the system does not trust

A **self-signed** certificate is one that no known authority vouches for, typical of test servers. The connection is refused.

The safe solution, in order of preference:

1. give the server a certificate from a recognised authority;
2. [pin the certificate](Client-Certificates-and-Pinning) of the server, with `selfSigned = true`.
   - Add the pin and set `selfSigned` in the same place.
   - `selfSigned` without a pin accepts any server.

## For tests only

```swift
import SOAPEngine

func prepareForTestServer() {
    let soap = SOAPEngine()
    #if DEBUG
    soap.selfSigned = true      // accepts ANY certificate: never in a released app
    #endif
}
```

> **Danger.** `selfSigned = true` **without a pinned certificate accepts any server**. Anyone on the network can pretend to be your service, read your data and receive your password.

## Plain HTTP

- Apple's *App Transport Security* blocks `http://` addresses in apps.
- You can add exceptions in the `Info.plist` of your app (see Apple's documentation of `NSAppTransportSecurity`).
  - The data then travels readable and can be changed on the way.

---

**Next:** [Client certificates and pinning](Client-Certificates-and-Pinning)
