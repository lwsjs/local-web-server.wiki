While we wait for the Nodejs core to include HTTP2 support you can experiment with the protocol using the [lws-http2](https://github.com/lwsjs/http2) server module.

1. Navigate into to your project

    ```
    $ cd example-project
    ```

1. Assuming you already installed local-web-server, next install [lws-http2](https://github.com/lwsjs/http2).

    ```
    $ npm install lws-http2 --save-dev
    ```

1. Launch an HTTP2 server by passing the module name `lws-http2` to `--server` (the `lws-` prefix is optional).

    ```
    $ ws --server http2
    Serving at http://mbp.local:8000, http://127.0.0.1:8000, http://192.168.0.100:8000
    ```
