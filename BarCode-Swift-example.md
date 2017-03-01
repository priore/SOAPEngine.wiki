```swift

        let soap = SOAPEngine()
        soap.actionNamespaceSlash = true
        soap.defaultTagName = nil   // set to nil for the following line of code
        // array of dictionary for parameters in specific order
        let params: [[String:Any]] = [
            ["Height": 100],
            ["Width": 150],
            ["Angle" : 0],
            ["Ratio" : 5],
            ["Module" : 0],
            ["Left" : 0],
            ["Top" : 0],
            ["CheckSum" : "true"],
            ["FontName" : "Arial"],
            ["BarColor" : "black"],
            ["BGColor" : "white"],
            ["FontSize" : 20],
            ["barcodeOption" : "None"],
            ["barcodeType" : "CodeEAN13"],
            ["checkSumMethod" : "None"],
            ["showTextPosition" : "BottomCenter"],
            ["BarCodeImageFormat" : "PNG"]
        ]
        soap.setValue(params, forKey:"BarCodeParam")
        soap.setValue("9783161484100", forKey:"BarCodeText")
        soap.requestURL("http://www.webservicex.net/genericbarcode.asmx",
                        soapAction: "http://www.webservicex.net/GenerateBarCode",
                        completeWithDictionary: { (statusCode: Int?, dict: [AnyHashable : Any]?) -> Void in
                        
                            let base64: NSData = NSData(base64Encoded: soap.stringValue(), options: NSData.Base64DecodingOptions(rawValue: 0))!
                            let barCodeImage: UIImage = UIImage(data: base64 as Data)!
                            
        }) { (error:Error?) -> Void in
            print(error!)
        }

```