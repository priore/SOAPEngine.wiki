## Overview

The `authorizationMethod` property allows to set the authentication in the header of the request or in the header of SOAP message.

### Values

|Name|Description|
|---|---|
|SOAP\_AUTH\_BASIC|[Basic Authentication](https://en.wikipedia.org/wiki/Basic_access_authentication) in the header of request.|
|SOAP\_AUTH\_BASICAUTH|Basic Authentication in the header of SOAP message.|
|SOAP\_AUTH\_DIGEST|Digest Authentication in the header of request.|
|SOAP\_AUTH\_TOKEN|[JWT](https://jwt.io) Token Authentication like a social token.|
|SOAP\_AUTH\_WSSECURITY|Web Services Security ([WS-Security, WSS]([@wikipedia](https://en.wikipedia.org/wiki/WS-Security))).|
|SOAP\_AUTH\_WSSECURITY\_TEXT|Web Services Security (WS-Security, WSS) with text password.|
|SOAP\_AUTH\_CUSTOM|Generic custom Authentication.|
|[SOAP\_AUTH\_PAYPAL](PayPal-example)|[PayPal](https://www.paypal.com) Authentication.|
|SOAP\_AUTH\_SOCIAL|Social Authentication (_no longer available_).|

### Samples

##### Basic Authentication in the header of request :


```objective-c
SOAPEngine *soap = [[SOAPEngine alloc] init];
    
soap.authorizationMethod = SOAP_AUTH_BASIC;
soap.username = @"my-username";
soap.password = @"my-password";
```

##### Basic Authentication in the header of SOAP message :


```objective-c
soap.authorizationMethod = SOAP_AUTH_BASICAUTH;
soap.username = @"my-username";
soap.password = @"my-password";
```

##### Digest Authentication in the header of request :

```objective-c
soap.authorizationMethod = SOAP_AUTH_DIGEST;
soap.username = @"my-username";
soap.password = @"my-password";
soap.realm = @"my-realm";
```

##### Token Authentication :

```objective-c
soap.authorizationMethod = SOAP_AUTH_TOKEN;
soap.token = @"bXktdXNl....tcGFzc3dvcmQ=";
```

##### Web Services Security (WS-Security, WSS) :

```objective-c
soap.authorizationMethod = SOAP_AUTH_WSSECURITY;
soap.username = @"my-username";
soap.password = @"my-password";
```

##### Web Services Security (WS-Security, WSS) with text password :


```objective-c
soap.authorizationMethod = SOAP_AUTH_WSSECURITY_TEXT;
soap.username = @"my-username";
soap.password = @"my-password";
```

##### Custom Authentication :

```objective-c
// SOAP custom header with attributes
soap.authorizationMethod = SOAP_AUTH_CUSTOM;
soap.header = @{
	@"username" : @{
		@"value" : @"my-password",
		@"attributes": @{ @"xmlns:": @"http://my-namespace" }
	}, @"password" : @"my-password"
};
```







