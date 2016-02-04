Welcome to the Nonweb Demo page!

This demo shows for each platform how to implement an oAuth authentication, which requires a login to retrieve an access token, and afterwards returning to the app. To do this, most platforms use an 'URL Scheme' (or 'protocol' on Windows). 

The table below shows for each platform and method if they are potentially vulnerable to URL Hijacking, i.e. another application registering the same URL Scheme or Protocol to intercept the callback.
The table's purpose is to show in one overview all the possibilities (and if they are vulnerable to URL Scheme duplication) per platform.

|   |Possible|
|---|---|
|**Windows**|   |
|WebView (protocol)|Y|   |
|Browser (protocol)|Y|   |
|WebAuthenticationBroker|N|
||&nbsp;|   |
|**Android**||
|Web Browser (URL Scheme)|Y|
|WebView (Navigation callbacks)|N|
|Chrome Custom Tabs (Navigation callbacks)|N|
||&nbsp;|   |
|**iOS**||
|Safari View Controller (URL Scheme)|Y|
|iOS Web View (URL Scheme)|Y|
|iOS9+ Universal Links|N|
||&nbsp;|   |
|**OSX**||
|Browser (URL Scheme)|Y|
|WebView (URL Scheme)|Y|

For more in-depth information about each possibility, please visit the corresponding Wiki-page for that platform.

