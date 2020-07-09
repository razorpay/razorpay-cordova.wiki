## This is a WIP FAQ for Razorpay | Frequently asked questions about the Razorpay Checkout

These FAQ's include usually faced integration problems of Razorpay.
## FAQ
**Question:** What should you do if you see the following error? 
```
dyld: Library not loaded: @rpath/libswiftCoreGraphics.dylib
  Referenced from: /private/var/mobile/Containers/Bundle/Application/696F0EAD-E2A6-4C83-876F-07E3D015D167/<Your_App>.app/Frameworks/<Framework_Name>.framework/<Framework_Name>
  Reason: image not found 
```

**Answer:** 

1. To work around this issue, set the `Embedded Content Contains Swift Code (EMBEDDED_CONTENT_CONTAINS_SWIFT)` build setting to YES in your app. 

For more info, you can follow this link - https://developer.apple.com/library/archive/qa/qa1881/_index.html

2. Ensure that you have the framework added in **Frameworks, Libraries, and Embed Content** under **Target settings - General**. Change **Embed status** from - **'Do not Embed'** to **'Embed & Sign'**.

##
**Question:** Is Capacitor supported in Razorpay Cordova Plugin? 

**Answer:** No we don't support Capacitor in our plugin right now, but you guys can create it as a feature request from **new issue** -> **feature request**. If it is already been raised then you can upvote it. It will help us to prioritize it in the future.

##

Follow this link if you want more FAQ's or if your issue is not reported here - https://razorpay.com/docs/payment-gateway/ios-integration/faq/