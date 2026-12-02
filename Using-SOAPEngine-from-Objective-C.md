SOAPEngine is written in Swift and works in Objective-C too. In Objective-C you receive the reply through a **delegate**: an object of yours that the library calls when the request ends.

## Import

```text
@import SOAPEngine;
```

Add the package as described in [Installation](Installation). Your target must have *Enable Modules (C and Objective-C)* turned on.

## Send a request

```objc
@import Foundation;
@import SOAPEngine;

@interface Greeter : NSObject <SOAPEngineProtocol>
@property (nonatomic, strong) SOAPEngine *soap;
- (void)greet:(NSString *)name;
@end

@implementation Greeter

- (void)greet:(NSString *)name {
    self.soap = [[SOAPEngine alloc] init];
    self.soap.delegate = self;
    self.soap.actionNamespaceSlash = YES;
    [self.soap setParam:name forKey:@"name" attributes:nil];
    [self.soap requestURL:@"https://example.com/service.asmx"
               soapAction:@"http://example.com/SayHello"];
}

- (void)soapEngine:(SOAPEngine *)soapEngine
    didCompletedWithDictionary:(NSDictionary<NSString *, id> *)dictionary
                              :(NSInteger)statusCode {
    NSString *greeting = [dictionary valueForKeyPath:@"Body.SayHelloResponse.SayHelloResult"];
    dispatch_async(dispatch_get_main_queue(), ^{
        NSLog(@"%@", greeting);
    });
}

- (void)soapEngine:(SOAPEngine *)soapEngine
         didFailed:(NSInteger)statusCode
                  :(NSError *)error {
    dispatch_async(dispatch_get_main_queue(), ^{
        NSLog(@"Error %ld: %@", (long)statusCode, error.localizedDescription);
    });
}

@end
```

## Good to know

- The delegate is **weak** and so is not kept alive by the engine: keep your `Greeter` in a property while the request runs.
- Spell the method names exactly. The second part of the name has no label: it is just `:`. A method with a different name is never called, and the compiler does not tell you.
- The callbacks run on a background thread.
- Reading the reply is explained in [Your First Request](Your-First-Request).

## Coming from 1.x

Your 1.x delegate and most 1.x methods still compile, many of them as deprecated. Read [MIGRATION.md](https://github.com/priore/SOAPEngine/blob/beta/2.0/MIGRATION.md) before you update: some behaviour changed without a compiler message.

---

**Next:** [Using SOAPEngine with SwiftUI and Async Await](Using-SOAPEngine-with-SwiftUI-and-Async-Await)
