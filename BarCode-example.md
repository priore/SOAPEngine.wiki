``` objective-c
    #import <SOAPEngine64/SOAPEngine.h>
    //#import <SOAPEngineOSX/SOAPEngine.h>
    //#import <SOAPEngineTV/SOAPEngine.h>

    SOAPEngine *soap = [[SOAPEngine alloc] init];
    soap.actionNamespaceSlash = YES;
    soap.defaultTagName = nil; // set to nil for the following line of code
    // array of dictionary for parameters in specific order
    NSArray *params = @[
                        @{@"Height" : @(100)},
                        @{@"Width" : @(150)},
                        @{@"Angle" : @(0)},
                        @{@"Ratio" : @(5)},
                        @{@"Module" : @(0)},
                        @{@"Left" : @(0)},
                        @{@"Top" : @(0)},
                        @{@"CheckSum" : @"true"},
                        @{@"FontName" : @"Arial"},
                        @{@"BarColor" : @"black"},
                        @{@"BGColor" : @"white"},
                        @{@"FontSize" : @(20)},
                        @{@"barcodeOption" : @"None"},
                        @{@"barcodeType" : @"CodeEAN13"},
                        @{@"checkSumMethod" : @"None"},
                        @{@"showTextPosition" : @"BottomCenter"},
                        @{@"BarCodeImageFormat" : @"PNG"}
                        ];
    [soap setValue:params forKey:@"BarCodeParam"];
    [soap setValue:@"9783161484100" forKey:@"BarCodeText"];
    [soap requestURL:@"http://www.webservicex.net/genericbarcode.asmx"
          soapAction:@"http://www.webservicex.net/GenerateBarCode"
          completeWithDictionary:^(NSInteger statusCode, NSDictionary *dict) {
    
              NSData *base64 = [[NSData alloc] initWithBase64EncodedData:soap.dataValue options:NSDataBase64DecodingIgnoreUnknownCharacters];
              UIImage *barCodeImage = [[UIImage alloc] initWithData:base64];
              
          } failWithError:^(NSError *error) {
              NSLog(@"Error: %@", error);
          }];
```
