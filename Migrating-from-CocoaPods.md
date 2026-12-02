Version 2.0 is distributed as a Swift package only: there is no 2.0 pod and no prebuilt framework. The 1.x versions on CocoaPods stay as they are.

## Steps

1. In your `Podfile`, delete the line of `SOAPEngine`.
2. In the folder of the project run:

```text
pod install
```

If SOAPEngine was your only pod and you want to remove CocoaPods completely, use `pod deintegrate` instead.

3. If you added the 1.x framework by hand, remove it from the target and from the project.
   - Remove also search paths and linker settings that you added only for it.
4. Add the package: [Installation](Installation).
5. Replace the old import.
   - In Swift replace the old import or bridging header with `import SOAPEngine`.
   - In Objective-C use `@import SOAPEngine;`.
6. Clean the build folder (**Product > Clean Build Folder**) and build.

## Dependencies

- The package downloads `Fuzi` (from the fork `priore/Fuzi`) and `HTMLSpecialCharacters`.
- An app cannot also depend on the original `Fuzi`, directly or through another package.
- The `Accounts` framework is not used any more.

---

**Next:** [Renamed and removed API](Migration-API-Changes)
