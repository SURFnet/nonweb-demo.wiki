#Introduction

Implementing oAuth2 on Windows and Windows Phone works practically similar like on other platforms: we either use an embedded WebView (x-ms-webview) or we redirect the user to the browser, which, on it's turn, returns us back to the application with either a token or an error message. However, Microsoft has a class to securely handle the oAuth2 authentication using the [WebAuthenticationBroker class](https://msdn.microsoft.com/nl-nl/library/windows/apps/windows.security.authentication.web.webauthenticationbroker.aspx?cs-save-lang=1&cs-lang=javascript).

#Investigated area

Besides the aforementioned methods of WebView and Browser, we investigated the WebAuthenticationBroker class.
Also, we investigated if there is a difference in implementation between JavaScript/WinJS and / or C# for both Windows / Windows Surface and Windows Phone. All tests are done in JavaScript/WinJS.

#protocol

much like on Android and iOS, a Windows app can register a protocol which acts like a url-scheme. For example, when an app registers 'foobar' as url-scheme, the app can be launched in a browser by entering: 'foobar://some/parameters'. This will launch the app, and the path will be passed on as parameters. For developers this is convenient, because this way external sources (like websites) can interact with the app. This is also one of the most common used types of callback for services to pass on a token to an app once the user has logged on. Downside is that the Protocol on Windows isn't bound to one app: another developer can register the same protocol name for his app, triggering a 'select app to open this with' on Windows, causing confusion to the user and possibly exposing the token to the wrong app.

#x-ms-webview

the [x-ms-webview](https://msdn.microsoft.com/en-us/library/windows/apps/dn301831.aspx) is an element in Windows RT which acts like a mini-browser inside an app.It can display HTML content from embedded data but also show external content from websites. Much like on other platforms, the x-ms-webview triggers events which the app developer can respond to.

The x-ms-webview is one of the least secure methods for oAuth; the user has no way of telling if the site he / she is visiting is secure because of the absence of the address bar (or the possibility of a faked address bar in case of a malicious app developer) and because the x-ms-webview is embedded inside an app, an app developer can potentially read the entered credentials once the user presses 'login', since that will trigger an event where the developer can respond to.

One other drawback of using the x-ms-webview is that it uses the aforementioned 'Protocol' to return to the app, which has it's own drawbacks and potential security risks. It is not possible to use a x-ms-webview without a protocol to return to; the OS detects that the url that is being opened is not part of the default protocols (like http, https, mailto) and will trigger a dialog, saying that this url cannot be opened. this happens before navigation, meaning that the app that contains the x-ms-webview cannot intercept the request.

#Web browser

One other familiar oAuth flow is by redirecting the user to the devices' browser, authenticate and redirects the user back to the application using the callback which was defined as the previous mentioned 'protocol'.

This flow will feel much more familiar for the user; it will also show the address bar, with which the user can verify if the site he or she is visiting, is actually secure.

One drawback of using this method is that, once the user has logged on and the callback url is activated, the user gets a dialog with a warning that the browser wants to open an app and if he or she wants to continue. This dialog is system-triggered and cannot be overridden. This might trigger the user to click 'no' and thus not returning to the app, which won't get the token. Also, as mentioned before, another application might register the same protocol name, resulting in the earlier mentioned dialog in which the user has to select an app to open.

#WebAuthenticationBroker

Microsoft's [WebAuthenticationBroker](https://msdn.microsoft.com/nl-nl/library/windows/apps/windows.security.authentication.web.webauthenticationbroker.aspx?cs-save-lang=1&cs-lang=javascript) is a class to handle SSO (Single Sign On) is a class specifically designed to handle these kinds of scenarios. When supplied with the URL and called the corresponding method, the system will open a dialog which immediately feels trusted by the user, since it's the same dialog Windows uses to log securely into it's own services like Outlook, Xbox Live etc. Once the user has finished logging on (or cancelled), the site calls a callback-URL which is unique for the app (for example: _ms-app://s-1-15-2-1668544952-1132098162-3287153653-926875653-937996570-661899771-2544785182/_). This URL is retrieved when the app is running and calling:
`Windows.Security.Authentication.Web.WebAuthenticationBroker.getCurrentApplicationCallbackUri().absoluteUri`
this URL is unique for that application; another application will not have the same app URL, and therefore cannot be intercepted. Also, because the dialog is a system dialog, it becomes modal and puts the app in a 'suspended' state. an app developer no longer has control over the contents and is not able to read / manipulate the data entered by the user. Also, the developer has no control whatsoever about the looks and feel of the UI of the dialog. for example, it's not possible to set an option to hide/show an addressbar or control dialogs,like 'would you like to save this password'. This is all handled by the WebAuthenticationBroker. Stored passwords are stored in the 'Credential Manager' under 'Web Credentials' and can be synced across devices which use the same Microsoft account. 
Note that the stored password will only be filled in if the user tries to authenticate using the WebAuthenticationBroker; using the browser or an in-app-browser (the x-ms-webview) will not show the stored password.

**NOTE: When creating a universal app, note that the retrieved callbackUri is different for each type of the app (Windows/Tablet or Windows Phone), so each version needs his own client_id defined**

On Windows 8, Windows 10 and Windows (RT) Tablets, when calling the **Windows.Security.Authentication.Web.WebAuthenticationBroker.AuthenticateAsync()**, the result will return in a either a success or failed callback (and returning the success result or reason of failure). 

On Windows Phone 8.1, the implementation is slightly different.
Instead of calling the same method like on Windows, the developer needs to call **Windows.Security.Authentication.Web.WebAuthenticationBroker.authenticateAndContinue()**. This will place the app in the background and launch the system dialog separately. Once the user is finished, the app is reactivated and will, in it's supplied activated arguments (which gets passed along by the system), mark that is was relaunched by the WebAuthenticationBroker, along with the supplied responseStatus and responseData which may hold the token.

(reason because it is slightly different is because of the fact that a Windows Phone is a low-memory device. To avoid running out of memory, the app is therefore suspended and relaunched afterwards.)

#Demo application
The demo application handles all three above mentioned scenarios. The demo is written in JavaScript / WinJS and can be opened and run using [Microsoft Visual Studio Express 2013 for Windows](https://www.microsoft.com/en-us/download/details.aspx?id=44914).

Because of the way Microsoft supports C#, Visual Basic, C++ and JavaScript for its own classes to support similar style code, the code in the demo application can easily be converted to C# or Visual Basic.

#Findings

The WebView proved to be the most unsafe approach; a malicious developer is able to obfuscate the url and even intercept the username / password. 
Opening a Web Browser is more more secure; the malicious App Developer has no access to the entered credentials, and only another app that has registered the same protocol name could intercept the response.
One possible way to prevent this, is to afterwards authenticate the token in the original app by calling an API endpoint on the server, however this still keeps the problem of the dialogs and System warning to open an application.
Microsofts' WebAuthenticationBroker seems the most secure of all; not only is it easy to implement (regardless of the language you've written your code in) it also provides a safe environment for the user.

# Can we prevent URL hijacking?
When investigating on how to prevent URL hijacking (i.e. another application or sniffer detects the URL your application queries for a token), there is not much you can do on the app side to completely prevent this. One option to make it more difficult though, is to send additional HTTP Headers with the request which can contain additional information such, for example: 'X-APPLICATION-ID' : '38a04497afc' which the server could verify to make sure that the calling app is indeed the authorized application. Unfortunately, this also isn't 100% water tight, since the smarter hacker would also intercept these
headers and send them along as well.

The same goes for URL Callback hijacking: On Windows, there is no system to determine which application is linked to the registered protocol, otherwise your app could check if there is more then one application registered for the same protocol and warn the user. Unfortunately, no such check exists at the moment.

One possible solution, but this would also require changes on the server, is that the application uses an id only known to the application and the server, with which the application can use to encode the received token and use this encoded token (possibly in combination with additional HTTP-headers) Even this approach would not be 100% safe, since this ID could be reverse-engineered in native apps (although, ofcourse, you could also encrypt this id inside the application before shipping the application, but, reverse-engineering could still reveal this id).

# Is it possible to install malicious software that captures the URL from your browser?
Although not commonly found, it seems there is a possibility to write code that intercepts the browser's URL. [http://www.codeproject.com/Articles/204929/Getting-current-browser-URL-with-VB-NET](http://www.codeproject.com/Articles/204929/Getting-current-browser-URL-with-VB-NET)
This is, however, an old article and may be obsolete, but it shows that the possibility is there.
How this can and will work in practice, however, is unknown. It would require more in-depth investigation to determine how to do it, however that is beyond the scope of the demo. In short: Even without an sniffer (like [Charles Proxy](https://www.charlesproxy.com) ) the chance is real that this is possible by malicious code. 

# Conclusion
For Windows 8 / 8.1, Windows 10 and Windows Phone, the best way to handle oAuth authentication seems to be the WebAuthenticationBroker class. It feels most safe to the user, has less dialogs where a user has to make a decision, and so far we were not able to create a scenario where we were able to intercept any information outside our own application.
As second option the Web Browser option would be recommended, providing there is a way to validate the token afterwards to make sure it has not been intercepted by a malicious app.