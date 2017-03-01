``` objective-c
	#import <SOAPEngine64/SOAPEngine.h>
	//#import <SOAPEngineOSX/SOAPEngine.h>
	//#import <SOAPEngineTV/SOAPEngine.h>

	// standard soap service (.asmx)
	SOAPEngine *soap = [[SOAPEngine alloc] init];
	soap.userAgent = @"SOAPEngine";
	soap.delegate = self; // use SOAPEngineDelegate

	[soap setValue:@"30" forKey:@"Celsius"];
	[soap requestURL:@"https://www.w3schools.com/xml/tempconvert.asmx"
		soapAction:@"https://www.w3schools.com/xml/CelsiusToFahrenheit"
		completeWithDictionary:^(NSInteger statusCode, NSDictionary *dict) {
			NSLog(@"Result: %f", [soap floatValue]);
	} failWithError:^(NSError *error) {
              NSLog(@"%@", error);
	}];

```
