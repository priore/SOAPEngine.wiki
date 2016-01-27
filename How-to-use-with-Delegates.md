``` objective-c
	#import <SOAPEngine64/SOAPEngine.h>
	//#import <SOAPEngineOSX/SOAPEngine.h>
	//#import <SOAPEngineTV/SOAPEngine.h>

	// standard soap service (.asmx)
	SOAPEngine *soap = [[SOAPEngine alloc] init];
	soap.userAgent = @"SOAPEngine";
	soap.delegate = self; // use SOAPEngineDelegate
	//soap.responseHeader = YES; // only for not Microsoft standard services (like Apache server)

	// each single value
	[soap setValue:@"my-value1" forKey:@"Param1"];
	[soap setIntegerValue:1234 forKey:@"Param2"];
	// service url without ?WSDL, and you can search the soapAction in the WSDL
	[soap requestURL:@"http://www.my-web.com/my-service.asmx" 
		  soapAction:@"http://www.my-web.com/My-Method-name"];
 
	#pragma mark - SOAPEngine Delegates

	- (void)soapEngine:(SOAPEngine *)soapEngine didFailWithError:(NSError *)error
	{
	    NSLog(@"%@", error);
	}

	- (void)soapEngine:(SOAPEngine *)soapEngine didFinishLoading:(NSString *)stringXML dictionary:(NSDictionary *)dict
	{
	    NSLog(@"%@", dict);
	}

```
