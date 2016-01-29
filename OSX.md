#Introduction

On OS X, OAuth authentication practically goes in the same way as on other devices; we either 'embed' a WebView or, open a browser to handle the login and return us back to the application once login has completed.
Unlike on Windows, there does not seem to be another option in the form like the Windows' WebAuthenticationBroker class. This leaves us only to the two aforementioned methods, which I will describe below and also my findings of these.

### General information ###
On OS X (and this also applies for iOS), when using both the WebView ór Browser authentication, the app registers a so-called **URL Scheme** (for example: sfoauth://) and additionally a **URL Identifier** (like sf4dca00da67c692296690e90c50c96b79). When, for example, Safari or a UIWebView tries to open an url which contains sfoauth:// , it will open the app, which, in turn, should check for a URL Identifier to determine it's validity and / or action. (to put it simply: in theory the URL Identifier could also contain an action, like: **sfoauth://openpage** or **sfoauth://logout** with additional parameters which an app can use to do a specific action (when being programmed to do so, ofcourse)).
Just as in Windows, a URL Scheme is not bound to one app; multiple apps can register the same URL Scheme and which app will be launched when the URL scheme is identified is unknown. According to Apple's documentation: "**Note: If more than one third-party app registers to handle the same URL scheme, there is currently no process for determining which app will be given that scheme.**"; this means the user won't be presented with a dialog in which he or she can select the appropriate app. Studies indicate, however, that the first app that uses the URL Scheme that is installed, will always be launched but this may not always be the case (as mentioned in the documentation from Apple).
For more info about registering and handling URL Schemes, see 
[https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Inter-AppCommunication/Inter-AppCommunication.html](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Inter-AppCommunication/Inter-AppCommunication.html#//apple_ref/doc/uid/TP40007072-CH6-SW1)

### In-app login using a WebView
Because iOS and OS X share practically the same codebase, most of the iOS components are also available on OS X (be it with a slightly different namespace).
On OS X, the **WebKit** framework has a component called **WebView**. Just like on iOS, the **WebView** can load web pages with an URL, or show HTML-rich content. 
For handling the authentication, the app will open a window with a **WebView** component and will load the authentication URL.
Once the user completes the login, the **WebView** will try to 'load' a predefined **URLScheme** which the app will respond too, and can handle accordingly like retrieving the access token and continue the apps' functionality. 
Although the WebView is part of the application, it is not possible to use a WebView without a registered URL Scheme to try to intercept the request; the OS will detect that the URL to be opened (for example sfoauth://) is not part of the default URL schemes (like http, https etc) and will prompt the user with a dialog that this URL can not be opened. this happens before navigation, meaning that the app can not intercept the URL and act accordingly.

### Login using a browser
The other familiar oAuth flow is by opening the authentication URL in the default installed browser. This flow will feel much more familiar for the user; it will also show the address bar,  with which the user can verify if the site he or she is visiting, 
is actually secure. Just as in the **WebView**, once login is complete the app will respond to the **URLScheme** and continue there. Another possibility with the Browser-approach is that the user may be prompted to save his password, or auto-fill it for him/her. The way passwords are then stored (either locally or 'in the cloud') is managed by the corresponding browser and service (iCloud Keychain for Apple's Safari, Google's Smart Lock for Chrome and 'Sync' for Firefox). The question to 'save password' cannot be disabled by the app.

### Comparison
Both WebView and Browser offer the same functionality since they look so much alike but both have their pro's and cons.
for **WebView**
Pro: In-App view; no other application is launched and the user stays inside the App's environment for authentication
Con: The user can't verify if the site he or she is visiting, is secure because of the absence of an address bar

for **Browser**
Pro: It will open the user's default browser, in which the user can validate if the site he or she is visiting, is secure by looking at the address bar
Con: Another application is opened, forcing the user to leave the app and continue in the browser until verification is done
# Can we prevent URL / URL Scheme hijacking?
When investigating on how to prevent URL hijacking (i.e. another application or sniffer detects the URL your application queries for a token) then there is not much you can do on the app side to completely prevent this. One option, though, is to send additional HTTP Headers with the request which can contain additional information such, for example: 'X-APPLICATION-ID' : '768698ACDxXZ which the server could verify to make sure that the calling app is indeed the authorized application. Unfortunately, this also isn't 100% water tight, since the smarter hacker would also intercept these
headers and send them along as well.

The same goes for URL Callback hijacking: On OSX (which uses the same URL Scheme as for iOS), there is no system to determine which application is linked to the registered URL Scheme, otherwise your
app could check if there is more then one application registered for the same protocol and warn the user. Unfortunately, no such check exists at the moment.
Apple's documentation states this as well: "**Note: If more than one third-party app registers to handle the same URL scheme, there is currently no process for determining which app will be given that scheme.**"
See [https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Inter-AppCommunication/Inter-AppCommunication.html](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Inter-AppCommunication/Inter-AppCommunication.html)

For more information about this topic, see also [http://erik.io/blog/2014/04/14/phishing-out-ios-url-schemes/](http://erik.io/blog/2014/04/14/phishing-out-ios-url-schemes/) for a more in-depth explanation.

One possible solution, but this would also require changes on the server, is that the application uses an id only known to the application and the server, with which the application can use to encode the received token and use this encoded token (possibly in combination with additional HTTP-headers)

# Conclusion
Considering the flow, I would recommend using the WebView for authentication, based on the fact that the user will stay in the app all the time giving a much smoother login-flow.

# Demo application
The Demo Application displays both methods, and can be opened in the recently released Xcode7 and will run on OS X 10.10+
