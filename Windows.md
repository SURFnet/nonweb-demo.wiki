#Introduction

Implementing oAuth2 on Windows and Windows Phone works practically similar like on other platforms: we either use an embedded WebView (x-ms-webview) or we redirect the user to the browser, which, on it's turn, returns us back to the application with either a token or an error message. However, Microsoft has a class to securely handle the oAuth2 authentication using the [WebAuthenticationBroker class](https://msdn.microsoft.com/nl-nl/library/windows.security.authentication.web.webauthenticationbroker.aspx#methods).

#Investigated area

Besides the aforementioned methods of WebView and Browser, we investigated the WebAuthenticationBroker class.
Also, we investigated if there is a difference in implementation between WinJS and / or C# for both Windows / Windows Surface and Windows Phone. All tests are done in WinJS (because previous expertise).

#protocol

much like on Android and iOS, a Windows app can register a protocol which acts like a url-scheme. For example, when an app registers 'foobar' as url-scheme, the app can be launched in a browser by entering: 'foobar://some/parameters'. This will launch the app, and the path will be passed on as parameters. For developers this is convenient, because this way external sources (like websites) can interact with the app. This is also one of the most common used types of callback for services to pass on a token to an app once the user has logged on. Downside is that the Protocol on Windows isn't bound to one app: another developer can register the same protocol name for his app, triggering a 'select app to open this with' on Windows, causing confusion to the user and possibly exposing the token to the wrong app.

#x-ms-webview

the [x-ms-webview](https://msdn.microsoft.com/en-us/library/windows/apps/dn301831.aspx) is an element in Windows RT which acts like a mini-browser inside an app.It can display HTML content from embedded data but also show external content from websites. Much like on other platforms, the x-ms-webview triggers events which the app developer can respond to.

The x-ms-webview is one of the least secure methods for oAuth; the user has no way of telling if the site he / she is visiting is secure, and because the x-ms-webview is embedded inside an app, an app developer can potentially read the entered credentials once the user presses 'login', since that will trigger an event where the developer can respond to.

One other drawback of using the x-ms-webview is that it uses the aforementioned 'Protocol' to return to the app, which has it's own drawbacks and potential security risks.

#Web browser

#Demo application

#Findings

# Conclusion
