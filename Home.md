*Feel free to edit this wiki. If something is missing or not clear, please raise a ticket.*

## The Basics

Local-web-server is a distribution of [lws](https://github.com/lwsjs/lws) bundled with a "starter pack" of useful middleware.

* [Launch a simple HTTP development web server](https://github.com/lwsjs/local-web-server/wiki/How-to-launch-a-development-web-server)
* [Launch a secure HTTPS development web server](https://github.com/lwsjs/local-web-server/wiki/How-to-launch-a-secure-local-web-server-(HTTPS))
    * [How to get the "green padlock" using the built-in certificate](https://github.com/lwsjs/local-web-server/wiki/How-to-get-the-%22green-padlock%22-using-the-built-in-certificate)
    * [How to get the "green padlock" using a new self-signed certificate](https://github.com/lwsjs/local-web-server/wiki/How-to-get-the-%22green-padlock%22-with-a-new-self-signed-certificate)
* [How to launch a secure HTTP2 development web server](https://github.com/lwsjs/local-web-server/wiki/How-to-launch-a-HTTP2-development-web-server)
* [Open a web app in your mobile browser by scanning a QR code](https://github.com/lwsjs/local-web-server/wiki/Open-a-web-app-in-your-mobile-browser-by-scanning-a-QR-code)
* [Configuration Management](https://github.com/lwsjs/local-web-server/wiki/Configuration-Management)
* [Using middleware](https://github.com/lwsjs/local-web-server/wiki/Using-middleware)
* [Verbose output](https://github.com/lwsjs/local-web-server/wiki/Verbose-output)
* [How to distribute with your project](https://github.com/lwsjs/local-web-server/wiki/how-to-distribute-local-web-server-with-your-project)
* [How to launch a browser together with the server](https://github.com/lwsjs/local-web-server/wiki/How-to-launch-a-browser-together-with-the-server)
* [How to use local-web-server programmatically (API Reference)](https://github.com/lwsjs/local-web-server/wiki/API-reference)
* [CLI usage options](https://github.com/lwsjs/local-web-server/wiki/CLI-usage)

## Default stack tutorials

This table shows each middleware in the default stack, in order, with a link to a usage tutorial.

| Name               | Description |
| ------------------ | ---- |
| ↓ [Basic Auth](https://github.com/lwsjs/basic-auth) | [How to password-protect a server using Basic Authentication](https://github.com/lwsjs/local-web-server/wiki/How-to-password-protect-a-server-using-Basic-Authentication). |
| ↓ [Body Parser](https://github.com/lwsjs/body-parser) | [How to access the body of an incoming request](https://github.com/lwsjs/local-web-server/wiki/How-to-access-the-body-of-an-incoming-request) |
| ↓ [Request Monitor](https://github.com/lwsjs/request-monitor) | Feeds traffic information to the `--verbose` output. |
| ↓ [Log](https://github.com/lwsjs/log) | [How to output an access log](https://github.com/lwsjs/local-web-server/wiki/How-to-output-an-access-log)<br>[How to visualise access logs with third-party tools](https://github.com/lwsjs/local-web-server/wiki/How-to-visualise-access-logs-with-third-party-tools) |
| ↓ [Cors](https://github.com/lwsjs/cors) | [How to configure Cross-Origin Resource Sharing (CORS)](https://github.com/lwsjs/local-web-server/wiki/How-to-configure-Cross-Origin-Resource-Sharing-(CORS)) |
| ↓ [Json](https://github.com/lwsjs/json) | Pretty-prints JSON responses. |
| ↓ [Rewrite](https://github.com/lwsjs/rewrite) | [How to rewrite URLs to local or remote destinations](https://github.com/lwsjs/local-web-server/wiki/How-to-rewrite-URLs-to-local-or-remote-destinations) |
| ↓ [Blacklist](https://github.com/lwsjs/blacklist) | [How to blacklist certain routes](https://github.com/lwsjs/local-web-server/wiki/How-to-blacklist-certain-routes) |
| ↓ [Conditional Get](https://github.com/lwsjs/conditional-get) | [How to use HTTP Conditional Requests](https://github.com/lwsjs/local-web-server/wiki/How-to-use-HTTP-Conditional-Requests) |
| ↓ [Mime](https://github.com/lwsjs/mime) | [How to customise mime types](https://github.com/lwsjs/local-web-server/wiki/How-to-customise-response-MIME-types) |
| ↓ [Compress](https://github.com/lwsjs/compress) | Compress responses using gzip.|
| ↓ [SPA](https://github.com/lwsjs/spa) | [How to serve a Single Page Application (SPA)](https://github.com/lwsjs/local-web-server/wiki/How-to-serve-a-Single-Page-Application-(SPA)) |
| ↓ [Static](https://github.com/lwsjs/static) | [How to serve static files](https://github.com/lwsjs/local-web-server/wiki/How-to-serve-static-files) |
| ↓ [Index](https://github.com/lwsjs/index) | Serves directory listings.|

## Other middleware plugins

These are not part of the default middleware stack but can be added to a custom stack.

| Name               | Description |
| ------------------ | ---- |
| [Redirect](https://github.com/lwsjs/redirect) | Perform a 302 Redirect if the requested URL matches a specified regular expression.<br>[How to redirect HTTP traffic to HTTPS](https://github.com/lwsjs/local-web-server/wiki/How-to-redirect-HTTP-traffic-to-HTTPS) (satisfies Lighthouse audit) |
| [Error Detail](https://github.com/lwsjs/err-detail) | Includes the error stack trace in the response. |

## Extending

* [How to create a middleware module](https://github.com/lwsjs/local-web-server/wiki/Creating-middleware)
* [How to create a custom response for login requests](https://github.com/lwsjs/local-web-server/wiki/Middleware-example:-a-custom-response-for-login-requests)
* [How to prototype a REST API](https://github.com/lwsjs/local-web-server/wiki/How-to-prototype-a-REST-API)
* [How to create a WebSocket server](https://github.com/lwsjs/local-web-server/wiki/How-to-create-a-Websocket-server)
* [How to mock a Server-Sent Events (SSE) service](https://github.com/lwsjs/local-web-server/wiki/How-to-mock-a-Server-Sent-Events-(SSE)-service)

## Plugins

If you publish a middleware module, don't forget to add the `lws-middleware` keyword.

* [lws middleware plugins on npm](https://npms.io/search?q=keywords%3Alws-middleware)
## API Reference

* [local-web-server](https://github.com/lwsjs/local-web-server/wiki/API-reference)
* [lws](https://github.com/lwsjs/lws/blob/master/doc/lws.md)
* [Middleware plugin](https://github.com/lwsjs/lws/blob/master/doc/middleware-plugin.md)
* [View plugin](https://github.com/lwsjs/lws/blob/master/doc/view-plugin.md)
