Login, certificates, encryption and settings: as written for 1.x, and as written for 2.0. Passwords and file names are placeholders.

## Login

Page: [authentication](Authentication).

**Before (1.x)**

```objc
@import Foundation;
@import SOAPEngine;

void prepareLogin(SOAPEngine *soap) {
    soap.authorizationMethod = SOAP_AUTH_WSSECURITY_TEXT;
    soap.username = @"my-username";
    soap.password = @"my-password";
}
```

**Now (2.0)**

```swift
import SOAPEngine

func prepareLogin(_ soap: SOAPEngine) {
    soap.authorization = SOAPEngine.AuthorizationType(username: "my-username",
                                                      password: "my-password",
                                                      authorization: .wssSecurityText)
}
```

## Client certificate

Page: [certificates](Client-Certificates-and-Pinning).

**Before (1.x)**

```objc
@import Foundation;
@import SOAPEngine;

void prepareCertificate(SOAPEngine *soap) {
    soap.clientCerficateName = @"client.p12";
    soap.clientCertificatePassword = @"my-password";
}
```

**Now (2.0)**

```swift
import SOAPEngine

func prepareCertificate(_ soap: SOAPEngine) {
    soap.certificates = [
        SOAPEngine.Certificate(fileName: "client.p12", password: "my-password", type: .default)
    ]
}
```

## Self-signed server with a pinned certificate

Page: [pinning](Client-Certificates-and-Pinning). In 2.0 the pin counts also with `selfSigned`: if your pin is out of date, the connection is now refused.

```swift
import SOAPEngine

func preparePin(_ soap: SOAPEngine) {
    soap.certificates = [SOAPEngine.Certificate(fileName: "server.cer", type: .pinning)]
    soap.selfSigned = true      // only together with the pin
}
```

## Encryption of values

Page: [AES256](AES256-Values). 3DES does not exist any more.

**Before (1.x)**

```objc
@import Foundation;
@import SOAPEngine;

void prepareEncryption(SOAPEngine *soap) {
    soap.encryptionType = SOAP_ENCRYPT_AES256;
    soap.encryptionPassword = @"my-password";
    [soap setValue:@"secret" forKey:@"value"];     // after the password
}
```

**Now (2.0):** the password is enough. Set it before the values, otherwise the request is not sent.

```swift
import SOAPEngine

func prepareEncryption(_ soap: SOAPEngine) {
    soap.encryptionPassword = "my-password"        // first
    soap.setParam("secret", forKey: "value")       // then the values
}
```

## The whole message in the reply

Page: [xPath](Selecting-Data-with-XPath).

**Before (1.x)**

```objc
@import Foundation;
@import SOAPEngine;

void wholeMessage(SOAPEngine *soap) {
    soap.responseHeader = YES;
}
```

**Now (2.0)**

```swift
import SOAPEngine

func wholeMessage(_ soap: SOAPEngine) {
    soap.xPath = "/*/*"      // Header and Body
}
```

## Versions and shared engine

Pages: [SOAP versions](SOAP-Versions), [other settings](Advanced-Request-Control).

```text
1.x:  soap.version = VERSION_WCF_1_1          2.0:  soap.version = .version_wcf_1_1
1.x:  [SOAPEngine sharedInstance]             2.0:  SOAPEngine.share
1.x:  soap.licenseKey = …                     2.0:  delete the line
```

The default timeout is now 60 seconds (1.x: 20): set `requestTimeout` if you need the old value.

---

**Next:** [Behaviour changes](Migration-Behaviour-Changes)
