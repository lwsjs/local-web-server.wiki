Each incoming request passes through the middleware stack configured for your server. If the built-in stack (described in the table below) does not meet your needs you can supply your own using `--stack`.

## Built-in middleware stack

If you do *not* set the `--stack` options the following default stack will be used. It is intended to cover the majority of typical development needs.

| Name               | Description |
| ------------------ | ---- |
| ↓ [Basic Auth](https://github.com/lwsjs/basic-auth) | Password-protect a server using Basic Authentication |
| ↓ [Body Parser](https://github.com/lwsjs/body-parser) | Parses the request body, making `ctx.request.body` available to downstream middleware.|
| ↓ [Request Monitor](https://github.com/lwsjs/request-monitor) | Feeds traffic information to the `--verbose` output.|
| ↓ [Log](https://github.com/lwsjs/log) | Outputs an access log or stats view to the console.|
| ↓ [Cors](https://github.com/lwsjs/cors) | Support for setting Cross-Origin Resource Sharing (CORS) headers |
| ↓ [Json](https://github.com/lwsjs/json) | Pretty-prints JSON responses. |
| ↓ [Rewrite](https://github.com/lwsjs/rewrite) | URL Rewriting. Use to re-route requests to local or remote destinations.|
| ↓ [Blacklist](https://github.com/lwsjs/blacklist) | Forbid access to sensitive or private resources|
| ↓ [Conditional Get](https://github.com/lwsjs/conditional-get) | Support for HTTP Conditional requests.|
| ↓ [Mime](https://github.com/lwsjs/mime) | Customise the mime-type returned with any static resource.|
| ↓ [Compress](https://github.com/lwsjs/compress) | Compress responses using gzip.|
| ↓ [Mock Response](https://github.com/lwsjs/mock-response) | Mock a response for any given request.|
| ↓ [SPA](https://github.com/lwsjs/spa) | Support for Single Page Applications.|
| ↓ [Static](https://github.com/lwsjs/static) | Serves static files.|
| ↓ [Index](https://github.com/lwsjs/index) | Serves directory listings.|

## How it works

Local-web-server uses [Koa](https://github.com/koajs/koa/) for its middleware stack. See [here](https://github.com/koajs/koa/blob/master/docs/guide.md) for a guide explaining how Koa middleware works, why middleware order is significant etc. See [here](https://github.com/koajs/koa/blob/master/docs/api/context.md) for the `ctx` object documentation.

## Using a personalised stack

A personalised stack can be created by passing middleware module names to `--stack`. If all you need is to serve static files, the following command is all you need.

```
$ ws --stack lws-static
Serving at http://mbp.local:8000, http://127.0.0.1:8000, http://192.168.0.100:8000
```

The `lws-` prefix in the module name is optional, the following command works the same.

```
$ ws --stack static
Serving at http://mbp.local:8000, http://127.0.0.1:8000, http://192.168.0.100:8000
```

You may now browse any file in the current folder, e.g. http://127.0.0.1:8000/README.md.

### Third party middleware

If you installed a third-party middleware module into your project you may include it using the same syntax.

```
$ npm install another-middleware --save-dev
$ ws --stack another-middleware
Serving at http://mbp.local:8000, http://127.0.0.1:8000, http://192.168.0.100:8000
```

If your project includes the source for a middleware module you may include it by file name.

```
$ ws --stack ./lib/another-middleware.js
Serving at http://mbp.local:8000, http://127.0.0.1:8000, http://192.168.0.100:8000
```

## Middleware order

Middleware order is significant. An incoming request is processed by each middleware in turn, in the order they were supplied to `--stack`. For example, if you are using a middleware which processes the body of a request then it must be placed downstream of the middleware which parses the body of a request (typically `lws-body-parser`). If you are experiencing unexpected issues with your stack, double-check middleware is supplied in the correct order.

## Middleware options

Each middleware module may define command-line options. For example, the `lws-static` module defines several command-line options - you can view them with this command:

```
$ ws --stack lws-static --help
```

Within the output you will find details of the middleware options:

![usage](https://image.ibb.co/n9WLXv/Screen_Shot_2017_07_08_at_17_11_49.png)

### Using config

Your preferred stack can be written to the config file like this.

```js
module.exports = {
  stack: [ 'spa', 'static', 'index' ]
}
```

### View built-in middleware list

If you need reminding of the built-in middleware modules names (in order to pass one or more of them to `--stack`), you can print them with this command.

```
$ ws middleware-list
[ 'lws-body-parser',
  'lws-request-monitor',
  'lws-log',
  'lws-cors',
  'lws-json',
  'lws-rewrite',
  'lws-blacklist',
  'lws-conditional-get',
  'lws-mime',
  'lws-compress',
  'lws-mock-response',
  'lws-spa',
  'lws-static',
  'lws-index' ]
```

## Create your own middleware

If you have a requirement not covered by the built-in middleware you can add your own.

* [How to create a middleware module](https://github.com/lwsjs/local-web-server/wiki/Creating-middleware)
    * [How to access the body of an incoming request](https://github.com/lwsjs/local-web-server/wiki/How-to-access-the-body-of-an-incoming-request)
* [How to create a websocket module](https://github.com/lwsjs/local-web-server/wiki/How-to-create-a-websocket-module)