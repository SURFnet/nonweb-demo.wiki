#Introduction

App developers face a choice when a user taps a URL to either launch a web browser, or build their own in-app browser using WebViews. Recently Chrome custom tabs API has been added as an option.

#Investigated area

Given a web OAuth flow, with a user credentials from outside the native android application, what are the effects of choosing WebView, Chrome Custom Tabs or web browsers from a security and user interaction point of view.

#WebView

WebView is a default component in the Android framework, available for usage in any application. The developer has control over the lifecycle of the WebView, can load, read, create and alter the content, intercept and alter the navigation.

Each WebView is running in its own sandbox. No history, cookies are shared with other WebViews, nor in the same application, or with WebViews of any other application. No data is saved once the WebView is destroyed. Every WebView starts with a clean state. It also doesn't share any data with the browser (mostly Chrome) on the device.

If the user has an active login session in the web browser, the use of WebViews forces a new login for the native Android application, possibly invalidating the web browser session.

#Chrome Custom Tabs

Chrome Custom Tabs are a special case of the "launch a browser to handle web content" scenario. The Chrome browser in the custom tabs mode has a minimalist look, no navigation bar (only an arrow to go back to the application), a read-only address bar, no tabs. By setting the colour of the toolbar and the back icon asset, the app developer can blend Chrome custom tabs in the overall design, make transitions between native and web content more seamless without having to resort to a WebView.

Chrome custom tabs are part of Chrome, a separate application. The content is loaded from a provided URL. It is not possible to create, read or alter the content. The custom tabs are a black box. Any active sessions or cookies are shared with the device-default Chrome browser. Any logins done in the custom tabs mode remain active in the Chrome browser.

Once custom tabs have been started, the application has no control. It only receives callbacks with the GET URLs of the Chrome navigation. The developer can start Chrome custom tabs but can not stop it.

For an OAuth flow, this means there is no way to automatically return to the application once authentication has been successful.

When the OAuth URL is open with a web browser, the application is paused and sent to the background. When the URL is open with custom tabs, Chrome prevents the application from being evicted by the system while on top of it, by raising its importance to the "foreground" level. This puts the application in a special state, outside the regular Android foreground/background.

#Web browser
An OAuth flow with a web browser is very similar to the Chrome custom tabs, except the user sees the full browser interface and knows he is in another application.

When the OAuth URL is open with a web browser, the application is paused and sent to the background. For Android users this is a normal flow, applications request other other applications to execute specialized tasks and give back the result.

For OAuth the user will see a full flow app -> web browser -> app.
These context switches require more time compared to the Chrome Custom Tabs solution. In addition, Chrome Custom Tabs can also warm up the process itself and preload the web page in the background, making the transition to it seamless.

#Demo application

Mobile apps cannot maintain the confidentiality of their client secret. Because of this, mobile apps must use an OAuth flow that does not require a client secret. The storage of the client ID is unrelated to the custom tabs or the WebView.

Due to the fact WebView can't prevent the parent application form intercepting the user credentials, only the browser and custom tabs are investigated.

The application uses 2 different client_id, for 2 different redirect URL flows. One is a special scheme URL, the other a regular HTTP.

Using a custom scheme URL, at the end of the flow, when a token is provided, the Android system uses the intent resolver to find what applications can handle the result. If the redirect URL matches more than one application, the user is presented with a choice. The applications in the list can not read the data until the user makes a selection. In normal circumstances, only the application that requested the token can handle the result and Android starts it by default, without any input from the user. The only way the demo redirect URL can match a second application is if the application deliberately copied the scheme in order to try to be chosen by the user.

# Can we prevent URL / URL scheme hijacking?

If the WebView is used, there's no hijacking to be done, since the app is never left.
Using Chrome Custom Tabs or the browser solution, the app is left, and it can theoretically not be guaranteed that it is the same app the user is returning to. For this, the malicious app has to:

* Use the same redirect scheme as our app
* Has to be installed on the users phone

If these conditions are all met, the user will be presented a selector window, where he can select between the app which should handle the URL. If the application was already smart enough to use our scheme, it will probably have the same name and icon. If the user selects the malicious app, it still needs to swap the authorization token for an access token, using the client secret (which could be reverse-engineered from any app).

####To sum it up:

The user has to need a malicious app installed with the same name and icon and the reverse-engineered authentication parameters of our app. The chances of this app being present are the same chances of this malicious app being installed instead of our trusted app.
If you think that the risk is there for your app that someone might create an impersonating malicious application, you can always go with the WebView solution, which can not be hijacked.

#Findings

The custom tabs demo is unable to work with a custom scheme return URL. The special "foreground" state of the client application makes the Android OS ignore it when the custom scheme is triggered and the Chrome browser does not handle the scheme, so the client can't intercept the token by the GET callback API.

Web browsers will not work with an HTTP return URL as they just load it, making the client application unable to determine the OAuth flow is complete.

# Conclusion
Chrome custom tabs can be used for OAuth if the auth flow ends with a "success" web page that instructs the users how to return to the application.
Due to the UI limitations and the possibility no custom tabs existing on the user's device, the web browser OAuth flow is the more reliable solution.