# Client Application

### Application Architecture
The Client Application is implemented as a web application and it is ported for Android using the WebView technology.  

The majority functionalities are implemented in JS, using pure web technologies. The communication between the web application and the server is performed via xmlhttprequest (AJAX).  

Some functionalities are implemented in the Android side. Those are photo capturing and location services. 

In order for the web application to communicate with the Android device, we utilize [the JavaScript Interface technology](https://developer.android.com/guide/webapps/webview.html#BindingJavaScript). 

In order for the Android device to communicate with the web application, we utilize [the WebView.evaluateJavascript method](https://developer.android.com/reference/android/webkit/WebView.html#evaluateJavascript(java.lang.String,%20android.webkit.ValueCallback%3Cjava.lang.String%3E)). 

### Building the UI
In order to display the map and the application's objects on the map, we utilize [the Google Maps JavaScript API](https://developers.google.com/maps/documentation/javascript/).
The UI is built using pure JS without any frameworks or libraries.

In order to retrieve the POIs near the user we utilize [the Javascript Google Places API reverse geocoding](https://developers.google.com/maps/documentation/geocoding/intro#ReverseGeocoding).

### Capturing Photos
In order to capture a new photo we start a new Android Activity using a `capture photo` intent. The photo is stored in the device's external storage. After that, the web application requests the photo from the Android side. The Android side reads the photo, converts it to base64 and passes it to the web application.

### Location Services
In order to get the user's current location we utilize [the Google Play services location APIs](https://developer.android.com/training/location/index.html).  
Whenever the location is available or the location changes, the Android device passes the new location to the web application.