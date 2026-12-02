The same task, as written for 1.x and as written for 2.0. The 1.x code here still **compiles** with 2.0, with warnings, but read the [behaviour changes](Migration-Behaviour-Changes). The 2.0 code is Swift; for Objective-C see [Using SOAPEngine from Objective-C](Using-SOAPEngine-from-Objective-C).

## Send values and receive the reply

Pages: [parameters](Sending-Parameters), [closures](Using-Closures).

**Before (1.x)**

```objc
@import Foundation;
@import SOAPEngine;

void greet(SOAPEngine *soap) {
    soap.actionNamespaceSlash = YES;
    [soap setValue:@"Anna" forKey:@"name"];
    [soap setIntegerValue:3 forKey:@"times"];

    // the reply and the error
    void (^completed)(NSInteger, NSDictionary *) = ^(NSInteger statusCode, NSDictionary *dict) {
        NSLog(@"%@", dict);
    };
    void (^failed)(NSError *) = ^(NSError *error) {
        NSLog(@"%@", error);
    };

    // the request
    [soap requestURL:@"https://example.com/service.asmx"
          soapAction:@"http://example.com/SayHello"
completeWithDictionary:completed
       failWithError:failed];
}
```

**Now (2.0)**

```swift
import SOAPEngine

func greet(_ soap: SOAPEngine) {
    soap.actionNamespaceSlash = true
    soap.setParam("Anna", forKey: "name")
    soap.setParam(3, forKey: "times")

    soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, status) in
        print(result ?? [:])
    }

    soap.didFailed { @Sendable status, error in
        print(status, error?.localizedDescription ?? "")
    }

    soap.requestURL("https://example.com/service.asmx",
                    soapAction: "http://example.com/SayHello")
}
```

## Read one value

Page: [reading the reply](Reading-the-Response).

**Before (1.x)**

```objc
@import Foundation;
@import SOAPEngine;

void readValue(SOAPEngine *soap) {
    // after the reply arrived
    NSInteger pages = [soap integerValue];
    NSString *text = [soap stringValue];
    NSLog(@"%ld %@", (long)pages, text);
}
```

**Now (2.0):** take the value from the result that the closure receives.

```swift
import SOAPEngine

func readValue(_ soap: SOAPEngine) {
    soap.didComplete { @Sendable (result: SOAPEngine.Dictionary?, _) in
        // all values of a reply are text
        let pages = Int(result?["Pages"] as? String ?? "") ?? 0
        print(pages)
    }
}
```

## Delegate

Page: [delegate](Using-the-Delegate). An **Objective-C** delegate of 1.x keeps working. A **Swift** delegate must rename one method:

```text
1.x:  func soapEngine(_ soapEngine: SOAPEngine, didBeforeSending request: NSMutableURLRequest) -> NSMutableURLRequest
2.0:  func soapEngine(_ soapEngine: SOAPEngine, didBeforeSendingURLRequest request: URLRequest) -> URLRequest?
```

If you do not rename it, it is never called, and nothing tells you.

## Notifications

Page: [notifications](Using-Notifications). The Objective-C constants of 1.x do not exist any more:

```text
1.x:  SOAPEngineDidFinishLoadingNotification
2.0:  SOAPEngine.Nofitication.didFinishLoading        (Swift)
      Nofitication.didFinishLoading                   (Objective-C)
```

```objc
@import Foundation;
@import SOAPEngine;

id observeEnd(SOAPEngine *soap) {
    NSNotificationCenter *center = [NSNotificationCenter defaultCenter];
    void (^block)(NSNotification *) = ^(NSNotification *note) {
        NSLog(@"%@", note.userInfo);
    };

    return [center addObserverForName:Nofitication.didFinishLoading
                               object:soap
                                queue:nil
                           usingBlock:block];
}
```

## Synchronous request

Page: [synchronous requests](Synchronous-Requests). In 2.0 it **blocks the thread**: never call it on the main thread.

**Before (1.x)**

```objc
@import Foundation;
@import SOAPEngine;

void loadNow(SOAPEngine *soap) {
    NSError *error = nil;
    NSDictionary *result = [soap syncRequestURL:@"https://example.com/service.asmx"
                                     soapAction:@"http://example.com/GetBook"
                                          error:&error];
    NSLog(@"%@ %@", result, error);
}
```

**Now (2.0)**

```swift
import Foundation
import SOAPEngine

func loadNow() {
    DispatchQueue.global().async {
        let soap = SOAPEngine()
        soap.actionNamespaceSlash = true
        do {
            let result: SOAPEngine.Dictionary? = try soap.syncRequestURL(
                "https://example.com/service.asmx",
                soapAction: "http://example.com/GetBook")
            print(result ?? [:])
        } catch {
            print(error.localizedDescription)
        }
    }
}
```

## Call through the WSDL

Page: [WSDL address](Calling-a-WSDL-URL).

**Before (1.x)**

```objc
@import Foundation;
@import SOAPEngine;

void callByName(SOAPEngine *soap) {
    [soap requestWSDL:@"https://example.com/service.asmx?wsdl" operation:@"SayHello"];
}
```

**Now (2.0)**

```swift
import SOAPEngine

func callByName(_ soap: SOAPEngine) {
    soap.requestURL("https://example.com/service.asmx?wsdl", soapAction: "SayHello")
}
```

---

**Next:** [Before and now: login, security and settings](Migration-Examples-Security-and-Settings)
