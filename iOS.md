#Introduction

When using OAuth authentication, Apple does not give us much choice for handling it. In the past there had been two ways to handle it: launching the built-in Safari browser, or using a WebView in the app itself. Some months ago, along with the debut of iOS 9, Apple has also introduced the Safari View Controller. This will be miniature browser window launchable from the app, but without leaving the app. The window has a button to go back to the previous window, a read-only URL bar, and the speed of Safari. The problem is, that it will only be available from iOS 9, which has not been released yet (expected to be in September 2015). The iOS adoption rates are quite good, iOS 8 will reach 90% of the supported within 1 year from being released to the public.
Another problem is that recently Apple does not allow the Safari browser solution anymore, leaving us currently only the WebView option. 
_Sources: [1](http://kickingbear.com/blog/archives/492), [2](https://discussion.evernote.com/topic/27026-my-app-is-rejected-by-apple-for-popup-the-oauth-login-page-in-safari-please-help/), [3](http://sixcolors.com/link/2014/09/when-apple-forces-an-app-to-be-less-secure/)_
In the following sections I will compare these options, and draw my conclusion based upon my findings.

# The three solutions
### In-app login
The iOS UI framework has a component called the **UIWebView** or just **WebView** for short. The WebView is used to display web pages inside an application, like a small web browser. The application can load URLs or own HTML content in this component, and can listen and react to the navigation of the user in the webpage.
For handling the authentication flow, we load the authentication URL inside this component, just like a browser, but without leaving the app. When the user has logged in, a redirect will happen to a so-called **redirect URL**, a predefined URL which is a trigger to open the application.
The application will receive this trigger, and will give the resulting access token to the component which has requested the login.

### Safari browser login
This solution is quite similar to the WebView flow. Instead of having an in-app component, we make use of the Safari browser, which is installed together with the operating system on each iOS device. We can make requests to this browser to open and show a page.
The redirect URL triggers are valid here as well, and the application will be opened as soon as Safari navigates to URL which we have set. From here the framework will return the access token to the component which has requested the login.

**NOTE:** In the past, there has been reports that Apple might reject apps that take the user outside the app to the Safari Browser to log on, and then redirecting back to the app. when targeting iOS < 9.0 (where you can not use the Safari View Controller) this is something to be aware of. For more info regarding this topic, see also [https://medium.com/@rrridges/when-security-conflicts-with-ux-who-wins-70ff0402991e#.d5vkp8ept](https://medium.com/@rrridges/when-security-conflicts-with-ux-who-wins-70ff0402991e#.d5vkp8ept)

### Safari View Controller
This is the option, which has not been released yet to the public. It works just like Safari, but does not make the user leave the app (like a hybrid between the previous 2 options). So the question is, why is it better? Here are a few reasons:
* Read-only URL bar: The user can see from the URL that he is not being lead to a scam / phishing site
* Faster than UIWebView
* _Done_ button to navigate back to the app easily
* Access to cookies and saved passwords: no need to login each time, it remembers previous logins just as Safari
* Easier to integrate: no need to write our own web browser
* The same convenient look in all apps: it will be a familiar interface to the user
Because the Safari View Controller is launched mostly for login prompts, and it can save passwords, there are a lot of times when it is launched and closed immediately, because the user was already logged in. In this case, we can [start the Safari View Controller as hidden](https://library.launchkit.io/how-ios-9-s-safari-view-controller-could-completely-change-your-app-s-onboarding-experience-2bcf2305137f), and if it does not close immediately, we show it. If it will close, the user won't see the controller being launched, and it will not lessen the user experience (just make sure you display a loading animation while the controller is being opened / closed).

### Comparison
The Safari browser and Safari View Controller look safer to the user, because he is already familiar with the interface, and can see what website he is being led to. Also they can save cookies and passwords (securely), which makes it a lot more convenient for integration with sites which need login.
The WebView is also [more vulnerable to attacks](http://blog.ioactive.com/2014/01/personal-banking-apps-leak-info-through.html).
However, lots of these threats have been patched since, and Apple was confident enough to disallow using the Safari browser for authentication. Their reasoning was that it unnecessarily opens another app, which does deteriorate the user experience.
Qua user experience, the best option right now is the Safari View Controller. By not leaving the app, and being the fastest option, the ability to start hidden, access to saved credentials it is no match to either Safari or the WebView.

# Can we prevent URL / URL Scheme hijacking?
When investigating on how to prevent URL hijacking (i.e. another application or sniffer detects the URL your application queries for a token) then there is not much you can do on the app side to completely prevent this. One option, though, is to send additional HTTP Headers with the request which can contain additional information such, for example: 'X-APPLICATION-ID' : '768698ACDxXZ which the server could verify to make sure that the calling app is indeed the authorized application. Unfortunately, this also isn't 100% water tight, since the smarter hacker would also intercept these
headers and send them along as well.

The same goes for URL Callback hijacking: On iOS, there is no system to determine which application is linked to the registered URL Scheme, otherwise your
app could check if there is more then one application registered for the same protocol and warn the user. Unfortunately, no such check exists at the moment.
Apple's documentation states this as well: "**Note: If more than one third-party app registers to handle the same URL scheme, there is currently no process for determining which app will be given that scheme.**"
See [https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Inter-AppCommunication/Inter-AppCommunication.html](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Inter-AppCommunication/Inter-AppCommunication.html)

For more information about this topic, see also [http://erik.io/blog/2014/04/14/phishing-out-ios-url-schemes/](http://erik.io/blog/2014/04/14/phishing-out-ios-url-schemes/) for a more in-depth explanation.

One possible solution, but this would also require changes on the server, is that the application uses an id only known to the application and the server, with which the application can use to encode the received token and use this encoded token (possibly in combination with additional HTTP-headers)

For iOS9+ however, there is a way to securely redirect the user back to your app with **Universal Links** (see [https://developer.apple.com/library/ios/documentation/General/Conceptual/AppSearch/UniversalLinks.html](https://developer.apple.com/library/ios/documentation/General/Conceptual/AppSearch/UniversalLinks.html).
In short, with Universal Links you place a .json-file on the root of your website, which contains the unique AppID and the links that, when the browser tries to open, will open your app. In your app's .plist-file, you set the associated domain(s) where iOS can retrieve that json file from. Since the app has a unique ID that can NEVER be used by another app, and since iOS will match the app's ID against the appId in the website's .json-file.

# Conclusion
Currently, the only option is using the WebView, because the Apple Safari-to-log-in ban and iOS 9 not being released yet.
Around September 2016, approximately one year after iOS9's release, it will be viable to use the Safari View Controller only since most users will be upgraded to iOS9 by then. Until then the option is to either use the WebView alone, or use both (iOS 9 uses Safari View Controller, iOS 8 and below use the WebView).


# Demo application
In the demo application all three solutions can be tried.
It can be opened using Xcode 7+