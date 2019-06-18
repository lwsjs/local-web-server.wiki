[Please see the lws API docs](https://github.com/lwsjs/lws/blob/master/doc/lws.md). The local-web-server programmatic API is identical to lws, the only difference being that local-web-server has a default stack while lws does not.

Trival example: 

```js
const LocalWebServer = require('local-web-server')
const ws = LocalWebServer.create({
  port: 9000,
  directory: 'public'
})

/* make requests */
// curl http://localhost:9000

/* shut down */
ws.server.close()
```