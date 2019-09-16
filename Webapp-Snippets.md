### App shell ###
App shell content are the HTML, CSS and/or JS files required to present a base shell for the user whenever a app is opened (https://developers.google.com/web/fundamentals/architecture/images/appshell.png). These files will be requested and cached prior to booting the app the first time. 

### manifest.json ###
The manifest file must be served from the same origin as the app shell content.

```JSON
{
  "name": "HL Design PWA",
  "short_name": "HL-PWA",
  "description": "Testapp",
  "theme_color": "#D7BDA0",
  "display": "fullscreen",
  "scope": "/../templates/",
  "start_url": "/../templates/index.html",
  "icons": [
    {
      "src": "logo_144.png",
      "sizes": "144x144",
      "type": "image/png"
    }
  ]
}
```

### Install Service Worker ###
Just like the manifest file, the service worker installation file must be served from the same origin as the app app shell content.
```javascript
if ('serviceWorker' in navigator) {
  window.addEventListener('load', function() {
    navigator.serviceWorker.register([URL_TO_SERVICE_WORKER_FILE]).then(function(registration) {
      // Registration was successful
      console.log('ServiceWorker registration successful with scope: ', registration.scope);
    }, function(err) {
      // registration failed :(
      console.log('ServiceWorker registration failed: ', err);
    });
  });
}
```