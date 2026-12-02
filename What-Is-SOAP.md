SOAP is a way for two programs to talk over the network: your app sends a **request** written in XML, and the server sends back a **reply**, also in XML. This page explains the few words you need. No experience is required.

## An example

You ask a service to greet a person. The request that travels to the server looks like this:

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <SayHello xmlns="http://example.com/">
      <name>Anna</name>
    </SayHello>
  </soap:Body>
</soap:Envelope>
```

The reply of the server:

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <SayHelloResponse xmlns="http://example.com/">
      <SayHelloResult>Hello, Anna!</SayHelloResult>
    </SayHelloResponse>
  </soap:Body>
</soap:Envelope>
```

**You do not write this XML.** SOAPEngine writes the request and reads the reply. Knowing its shape helps you when something does not work.

## The words you will meet

| Word | What it means |
|------|---------------|
| **Operation** (or method) | what you ask the service to do, here `SayHello` |
| **Parameter** | a value that you send, here `name` |
| **Envelope** | the outer XML element that contains the whole message |
| **Header** | an optional part of the envelope, often used for the login |
| **Body** | the part of the envelope with the operation or its result |
| **Namespace** | a text, often looking like a web address, that says which service an element belongs to, here `http://example.com/`. It does not need to open in a browser |
| **SOAPAction** | a text that names the operation, often the namespace followed by the operation |
| **WSDL** | a document, published by the service, that describes its address and operations |
| **SOAP fault** | the way a service reports an error inside the reply |
| **ASMX**, **WCF** | two Microsoft technologies used to build services. Their addresses often end with `.asmx` or `.svc` |

## What you need before you write code

Three values, which you find in the [WSDL](Reading-a-WSDL) or ask to who runs the service:

1. the **address** of the service;
2. the **SOAPAction** of the operation;
3. the **names of the parameters**, spelled exactly, capital letters included.

---

**Next:** [Installation](Installation)
