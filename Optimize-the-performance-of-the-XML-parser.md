``` objective-c
    #import <SOAPEngine64/SOAPEngine.h>
    //#import <SOAPEngineOSX/SOAPEngine.h>
    //#import <SOAPEngineTV/SOAPEngine.h>

    // Super-fast, lightweight, easy to use XML parser
    // complete parse: https://github.com/priore/TBXML
    // cocoapods: pod 'TBXML', :git => 'https://github.com/priore/TBXML.git'
    #import "TBXML.h"               // origin: https://github.com/71squared/TBXML
    #import "TBXML+NSDictionary.h"  // origin: https://gist.github.com/romainbriche/1922643

    SOAPEngine *soap = [[SOAPEngine alloc] init];
    soap.delegate = self; // use SOAPEngineDelegate
    //soap.responseHeader = YES; // only for not Microsoft standard services (like Apache server)

    [soap setValue:@"my-value1" forKey:@"Param1"];
    [soap setIntegerValue:1234 forKey:@"Param2"];
    [soap requestURL:@"http://www.my-web.com/my-service.asmx" 
    	  soapAction:@"http://www.my-web.com/My-Method-name"];
 
    #pragma mark - SOAPEngine Delegates

    - (void)soapEngine:(SOAPEngine *)soapEngine didFailWithError:(NSError *)error
    {
        NSLog(@"%@", error);
    }

    - (NSData *)soapEngine:(SOAPEngine *)soapEngine didBeforeParsingResponseData:(NSData *)data
    {
        NSDictionary *dict = [TBXML dictionaryWithXMLData:data]; // fast parser
        NSLog(@"%@", dict);
    
        return nil;
    }

```
