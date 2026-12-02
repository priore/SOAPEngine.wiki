Short answers, with links.

**Do I need to write XML?** No. See [Your first request](Your-First-Request).

**Do I need a license key?** No. SOAPEngine is free, under the Apache 2.0 license.

**CocoaPods?** 2.0 is installed with [Swift Package Manager](Installation) only.

**Is there `async`/`await`?** Yes: [`asyncRequestURL` and `streamRequestURL`](Using-SOAPEngine-with-SwiftUI-and-Async-Await).

**Can I call JSON services?** No: use `URLSession`. The library speaks SOAP and [plain XML](REST-Mode).

**Does it create Swift classes from a WSDL?** No. You write the parameters, and optionally [`Decodable` models](Decoding-into-Swift-Types).

**Why are numbers strings?** XML has no types in a reply: see [Reading](Reading-the-Response).

**Why does the app crash or warn when updating the screen?** Callbacks arrive in the [background](Threads-and-the-Main-Queue).

**Can I reuse one engine?** Yes: see [Several requests](Multiple-Requests-and-Cancel). One engine per request is the simplest.

**Social login, 3DES?** Removed in 2.0: see [Migration](Migrating-from-1x).

**Where is the 1.x documentation?** [Here](Version-1x-Documentation).

**How do I report a problem?** Open an issue on [GitHub](https://github.com/priore/SOAPEngine/issues), without passwords, real addresses or personal data.

---

**Next:** [Known limitations](Known-Limitations)
