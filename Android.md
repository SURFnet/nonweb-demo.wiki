#Introduction

App developers face a choice when a user taps a URL to either launch a web browser, or build their own in-app browser using WebViews. Recently Chrome custom tabs API has been added as an option.

#Investigated area

Given a web OAuth flow, with a user credentials form outside the native android application, what are the effects of choosing WebView, Chrome custom tabs or web browsers from a security and user interaction point of view.

#WebViews

WebView is a component in the Android framework, part of the application. The developer has control over the lifecycle of the WebView, can load, read , create and alter the content, intercept and alter the navigation.

WebView is separated from any other application. No history, cookies are shared with the WebView. No data is saved once the WebView is destroyed. Every WebView starts with a clean state.

For OAuth purposes WebView offer no security, the app developer can read the user credentials as they are inputed in the login form.

If the user has an active login session in the web browser, the use of WebViews forces a new login for the native Android application, possibly invalidating the web browser session.

#Chrome Custom Tabs

Chrome custom tabs are a special case of the launch a browser to handle web content scenario. The Chrome browser in the custom tabs mode has a minimalist look, no navigation bar, no address bar, no tabs. By setting the colour of the toolbar and the back icon asset, the app developer can blend Chrome custom tabs in the overall design, make transitions between native and web content more seamless without having to resort to a WebView.

Chrome custom tabs are the Chrome implementation of the native to web content transition. Other browsers and apps can decide to offer an identical API and the developers are free to choose any custom tabs running on the device. The mechanism of discovering custom tabs applications is based on the Android intent resolver. The application requests from the OS a list of all apps that can handle the URL and have the custom tabs API. The developer can differentiate the apps by package name and if available, select Chrome.

Chrome custom tabs are part of Chrome, a separate application. The content is loaded from a provided URL. It is not possible to create, read or alter the content. The custom tabs are a black box. Any active sessions or cookies are shared with the custom tabs mode. Any logins done in the custom tabs mode remain active in the Chrome browser.

Once custom tabs have been started, the application has no control. It only receives callbacks with the GET URLS of the Chrome navigation. The developer can start Chrome custom tabs but can not stop it.

For an OAuth flow, this means there is no way to automaticity return to the application once authentication has been successful.

When the OAuth URL is open with a web browser, the application is paused and sent to the background. When the URL is open with custom tabs, Chrome prevents the application from being evicted by the system while on top of it, by raising its importance to the "foreground" level. This puts the application in a special state, outside the regular Android foreground/background.

#Web browser
An OAuth flow with a web browser is very similar to the Chrome custom tabs, except the user sees the full browser interface and knows he is in another application.

When the Oauth URL is open with a web browser, the application is paused and sent to the background. For Android users this is a normal flow, applications request other other applications to execute specialised tasks and give back the result.

For OAuth the user will see a full flow app -> web browser -> app.

#Demo application

Mobile apps cannot maintain the confidentiality of their client secret. Because of this, mobile apps must use an OAuth flow that does not require a client secret. The storage of the client id is unrelated to the custom tabs or the WebView.

Due to the fact WebView can't prevent the parent application form intercepting the user credentials, only the browser and custom tabs are investigated.

The application uses 2 different client_id, for 2 different redirect url flows. One is a special scheme url, the other a regular http.

Using a custom scheme url, at the end of the flow, when a token is provided, the Android system uses the intent resolver to find what applications can handle the result. If the redirect url matches more than one application, the user is presented with a choice. The applications in the list can not read the data until the user makes a selection. In normal circumstances, only the application  that requested the token can handle the result and Android starts it by default, no input from the user. The only way the demo redirect url can match a second application is if the application deliberately copied the scheme in order to try to be chosen by the user.

# Findings

The custom tabs demo is unable to work with a custom scheme return url. The special "foreground" state of the client application makes the Android OS ignore it when the custom scheme is triggered and the Chrome browser does not handle the scheme, so the client can't intercept the token by the GET callback API.

Web browsers will not work with an HTTP return url as they just load it, making the client application unable to determine the OAuth flow is complete.

# Conclusion
Chrome custom tabs can be used for OAuth if the auth flow ends with a "success" web page that instructs the users how to return to the application.
Due to the UI limitations and the possibility no custom tabs exist on the user's device, the web browser OAuth flow is the more reliable solution.