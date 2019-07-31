Hier demonstriere ich kurz, wie man eine HTTP-Abfrage via XMLHttpRequest durchführt.

```javascript
var url = "http://coli-conc.gbv.de/api/status";
var XMLHttpRequest  = Components.Constructor("@mozilla.org/xmlextras/xmlhttprequest;1", "nsIXMLHttpRequest");
var request = XMLHttpRequest();
request.open("GET", url, false); // third argument `false` => synchronous request
request.send(null);
if (request.readyState == 4 && request.status == 200) {
  alert("Success!");
  // var response = JSON.parse(request.responseText);
} else {
  alert("Failure...");
}
```

Zum Parsen der Antwort wird ein Polyfill für JSON benötigt, siehe [hier](https://github.com/gbv/cocoda-winibw/wiki/JavaScript-Polyfills#json).
