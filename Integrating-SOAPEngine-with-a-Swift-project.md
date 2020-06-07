## Overview

As Apple introduced [Swift](https://developer.apple.com/library/prerelease/ios/documentation/swift/conceptual/swift_programming_language/index.html), their new programming language, you probably wonder how easily you can integrate it with existing Objective-C libraries that are available via [CocoaPods](http://cocoapods.org/).

You begin with creating a `Podfile`:

```pod 'SOAPEngine', '~> 1.0.0'```

and running `pod install` to install pods in your project.

Nice, so far so good. Cocoapods successfully integrated with [Xcode](https://developer.apple.com/xcode/) project. All we need to do now is to import our pod header file into Swift project. How do you do that?

Definitely not by adding #import <SOAPEngine64/SOAPEngine.h> to a Swift file as it would result in this error:

```
Expected expression
Expected identifier in import declaration
```

To expose Objective-C files to Swift you must use **Objective-C bridging header**, as [Mix and Match](https://developer.apple.com/library/prerelease/ios/documentation/swift/conceptual/buildingcocoaapps/MixandMatch.html) section of [Using Swift with Cocoa and Objective-C](https://developer.apple.com/library/prerelease/ios/documentation/swift/conceptual/buildingcocoaapps/index.html) documentation explains.

To do so, you must create a new Objective-C header file, let’s call it `Example-Bridging-Header.h`, and add it to the project. Then, you need to set Objective-C Bridging Header for your target:

![Xcode Bridging Header](http://michal.codes/images/post-xcode-bridge.png)

and finally add import statement to the **bridge header**:

```#import <SOAPEngine64/SOAPEngine.h>```

Now you can use your pods in Swift.

``` swift
        var soap = SOAPEngine()
        soap.userAgent = "SOAPEngine"
        soap.actionNamespaceSlash = true
        soap.version = VERSION_1_1
        soap.responseHeader = true // use only for non standard MS-SOAP service
        
        soap.setValue("param-value", forKey: "param-name")
        soap.requestURL("http://www.my-web.com/my-service.asmx",
            soapAction: "http://www.my-web.com/My-Method-name",
            completeWithDictionary: { (statusCode : Int, 
            					 dict : [AnyHashable : Any]?) -> Void in
                
                var result:Dictionary = dict! as Dictionary
                print(result)
                
            }) { (error : Error?) -> Void in
                
                print(error)
        }
```

### References

* [Swift and Objective-C in the Same Project](https://developer.apple.com/library/prerelease/ios/documentation/swift/conceptual/buildingcocoaapps/MixandMatch.html)
* [The Swift Programming Language](https://developer.apple.com/library/prerelease/ios/documentation/swift/conceptual/swift_programming_language/index.html)
* [Integrating Cocoapods with a Swift project](http://michal.codes/integrating-cocoapods-with-a-swift-project/)