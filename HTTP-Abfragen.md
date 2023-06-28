Hier demonstriere ich kurz, wie man in WinIBW4 eine HTTP-Abfrage durchführt.

```javascript
var url = "https://coli-conc.gbv.de/api/status"
var request = new ActiveXObject("MSXML2.ServerXMLHTTP.6.0")
request.open("GET", url, false) // third argument `false` => synchronous request
request.send(null)
if (request.readyState == 4 && request.status == 200) {
  alert("Success!")
  // var response = JSON.parse(request.responseText)
} else {
  alert("Failure...")
}
```

Zum Parsen der Antwort wird ein Polyfill für JSON benötigt, siehe [hier](https://github.com/gbv/cocoda-winibw/wiki/JavaScript-Polyfills#json).
