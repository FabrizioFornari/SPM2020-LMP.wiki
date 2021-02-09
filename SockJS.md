<img src="https://upload.wikimedia.org/wikipedia/commons/9/96/Socket-io.svg" alt="sockjs" width="250" height="250" />

_**SockJS**_ is a browser JavaScript library that provides a WebSocket-like object. 
SockJS gives you a coherent, cross-browser, Javascript API which creates a low latency, full duplex, cross-domain communication channel between the browser and the web server.&nbsp&nbsp

Under the hood SockJS tries to use _**native WebSockets**_ first. 
If that fails it can use a variety of browser-specific transport protocols and presents them through WebSocket-like abstractions.&nbsp&nbsp

SockJS is intended to work for all modern browsers and in environments which don't support the WebSocket protocol -- for example, behind restrictive corporate proxies.&nbsp&nbsp

SockJS-client does require a _**server counterpart**_: SockJS-node is a SockJS server for Node.js.&nbsp&nbsp

_**Philosophy:**_
* The API should follow HTML5 Websockets API as closely as possible.
* All the transports must support cross domain connections out of the box. It's possible and recommended to host a SockJS server on a different server than your main web site.
* There is support for at least one streaming protocol for every major browser.
* Streaming transports should work cross-domain and should support cookies (for cookie-based sticky sessions).
* Polling transports are used as a fallback for old browsers and hosts behind restrictive proxies.
* Connection establishment should be fast and lightweight.
* No Flash inside (no need to open port 843 - which doesn't work through proxies, no need to host 'crossdomain.xml', no need to wait for 3 seconds in order to detect problems)