```swift

        let soap = SOAPEngine()
        soap.actionNamespaceSlash = true
        soap.setFloatValue(30.0, forKey: "Celsius")
        soap.requestURL("https://www.w3schools.com/xml/tempconvert.asmx",
                        soapAction: "https://www.w3schools.com/xml/CelsiusToFahrenheit",
                        completeWithDictionary: { (statusCode: Int?, dict: [AnyHashable : Any]?) -> Void in
                        
                            print(soap.floatValue())
                            
        }) { (error:Error?) -> Void in
            print(error!)
        }

```