Eine Liste von möglichen hilfreichen Polyfills.

## JSON
Code aus den [MDN web docs](https://developer.mozilla.org/it/docs/Web/JavaScript/Reference/Global_Objects/JSON), leicht angepasst (WinIBW hat kein `window`-Objekt), und komprimiert mit [JSCompress](https://jscompress.com):

```javascript
if(!JSON)var JSON={parse:function(sJSON){return eval("("+sJSON+")")},stringify:function(){function i(r){return t[r]||"\\u"+(r.charCodeAt(0)+65536).toString(16).substr(1)}var f=Object.prototype.toString,a=Array.isArray||function(r){return"[object Array]"===f.call(r)},t={'"':'\\"',"\\":"\\\\","\b":"\\b","\f":"\\f","\n":"\\n","\r":"\\r","\t":"\\t"},c=/[\\"\u0000-\u001F\u2028\u2029]/g;return function r(t){if(null==t)return"null";if("number"==typeof t)return isFinite(t)?t.toString():"null";if("boolean"==typeof t)return t.toString();if("object"==typeof t){if("function"==typeof t.toJSON)return r(t.toJSON());if(a(t)){for(var n="[",e=0;e<t.length;e++)n+=(e?", ":"")+r(t[e]);return n+"]"}if("[object Object]"===f.call(t)){var o=[];for(var u in t)t.hasOwnProperty(u)&&o.push(r(u)+": "+r(t[u]));return"{"+o.join(", ")+"}"}}return'"'+t.toString().replace(c,i)+'"'}}()};
```
Size: 864 bytes.

## Array.prototype.find
Code von [hier](https://github.com/jsPolyfill/Array.prototype.find/blob/master/find.js), leicht angepasst, und komprimiert mit [JSCompress](https://jscompress.com):

```javascript
Array.prototype.find=Array.prototype.find||function(r){if("function"!=typeof r)throw new TypeError("callback must be a function");for(var t=Object(this),n=arguments[1],o=0;o<t.length;o++){var e=t[o];if(r.call(n,e,o,t))return e}};
```
Size: 229 bytes.

## Array.prototype.filter
Code aus den [MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter),  komprimiert mit [JSCompress](https://jscompress.com):

```javascript
Array.prototype.filter||(Array.prototype.filter=function(t,r){"use strict";if("Function"!=typeof t&&"function"!=typeof t||!this)throw new TypeError;var i=this.length>>>0,e=new Array(i),o=this,n=0,f=-1;if(void 0===r)for(;++f!=i;)f in this&&t(o[f],f,o)&&(e[n++]=o[f]);else for(;++f!=i;)f in this&&t.call(r,o[f],f,o)&&(e[n++]=o[f]);return e.length=n,e});
```
Size: 351 bytes.

## Array.prototype.map
Code aus den [MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map),  komprimiert mit [JSCompress](https://jscompress.com):

```javascript
Array.prototype.map||(Array.prototype.map=function(r){var t,n,o;if(null==this)throw new TypeError("this is null or not defined");var e=Object(this),i=e.length>>>0;if("function"!=typeof r)throw new TypeError(r+" is not a function");for(1<arguments.length&&(t=arguments[1]),n=new Array(i),o=0;o<i;){var a,p;o in e&&(a=e[o],p=r.call(t,a,o,e),n[o]=p),o++}return n});
```
Size: 362 bytes.

## Array.prototype.forEach
Code aus den [MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach),  komprimiert mit [JSCompress](https://jscompress.com):

```javascript
Array.prototype.forEach||(Array.prototype.forEach=function(r){var o,t;if(null==this)throw new TypeError("this is null or not defined");var n=Object(this),e=n.length>>>0;if("function"!=typeof r)throw new TypeError(r+" is not a function");for(1<arguments.length&&(o=arguments[1]),t=0;t<e;){var i;t in n&&(i=n[t],r.call(o,i,t,n)),t++}});
```
Size: 334 bytes.

## Array.prototype.includes
Code von [hier](https://mariusschulz.com/blog/ecmascript-2016-array-prototype-includes),  komprimiert mit [JSCompress](https://jscompress.com):

```javascript
Array.prototype.includes||(Array.prototype.includes=function(r,t){if(null==this)throw new TypeError('"this" is null or not defined');var e=Object(this),n=e.length>>>0;if(0==n)return!1;var i,o,a=0|t,u=Math.max(0<=a?a:n-Math.abs(a),0);for(;u<n;){if((i=e[u])===(o=r)||"number"==typeof i&&"number"==typeof o&&isNaN(i)&&isNaN(o))return!0;u++}return!1});
```
Size: 348 bytes.
