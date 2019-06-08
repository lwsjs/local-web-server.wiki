<pre><code><u>local-web-server</u>

  A modular HTTP, HTTPS and HTTP2 command-line web server for personalised, full-stack web development.

<u>Synopsis</u>

  $ ws &lt;options&gt;

<u>Server Options</u>

  Options set on the server.

  --port, -p <u>number</u>             The port number to listen on.
  --hostname <u>string</u>             The hostname or IP address to bind to. Defaults to 0.0.0.0 (any host).
  --max-connections <u>number</u>      The maximum number of concurrent connections supported by the server.
  --keep-alive-timeout <u>number</u>   The period (in milliseconds) of inactivity a connection will remain open
                                before being destroyed. Set to `0` to keep connections open indefinitely.

  HTTPS/TLS specific options.

  --https                    Enable HTTPS using a built-in TLS certificate registered to the hosts
                             127.0.0.1 and localhost.
  --http2                    Enable HTTP2 using a built-in TLS certificate registered to the hosts
                             127.0.0.1 and localhost.
  --key <u>file</u>                 Private key. Supply along with --cert to launch a https server.
  --cert <u>file</u>                Certificate chain. Supply along with --key to launch a https server.
  --pfx <u>file</u>                 Optional PFX or PKCS12 encoded private key and certificate chain. An
                             alternative to providing --key and --cert.
  --ciphers <u>string</u>           Optional cipher suite specification, replacing the default.
  --secure-protocol <u>string</u>   Optional SSL method to use, default is "SSLv23_method".

<u>Extension Options</u>

  --stack <u>path</u> <u>...</u>   Construct a middleware stack using the modules provided.
  --view <u>path</u>        A path to a custom view module

<u>Middleware stack</u>

  ↓ BasicAuth        Password-protect a server using Basic Authentication.
  ↓ BodyParser       Parses the request body, making `ctx.request.body` available to downstream middleware.
  ↓ RequestMonitor   Feeds traffic information to the `--verbose` output.
  ↓ Log              Outputs an access log or stats view to the console.
  ↓ Cors             Support for setting Cross-Origin Resource Sharing (CORS) headers.
  ↓ Json             Pretty-prints JSON responses. Also converts node object streams to binary.
  ↓ Compress         Compress responses using gzip.
  ↓ Rewrite          URL Rewriting. Use to re-route requests to local or remote destinations.
  ↓ Blacklist        Forbid access to sensitive or private resources.
  ↓ ConditionalGet   Support for HTTP Conditional requests.
  ↓ Mime             Customise the mime-type returned with any static resource.
  ↓ Range            Support for HTTP Range Requests.
  ↓ SPA              Support for Single Page Applications.
  ↓ Static           Serves static files.
  ↓ Index            Serves directory listings.

<u>Middleware options</u>

  --auth.user <u>string</u>             Basic authentication username
  --auth.pass <u>string</u>             Basic authentication password
  --log.format, -f <u>string</u>        Possible values: 'stats', 'logstalgia' or anything defined by
                                 https://github.com/expressjs/morgan, typically 'dev', 'combined', 'short',
                                 'tiny' or a custom format (e.g. ':method -> :url')
  --cors.origin                  `Access-Control-Allow-Origin` value. Default is the request Origin header.
  --cors.allow-methods           `Access-Control-Allow-Methods` value. Default is
                                 "GET,HEAD,PUT,POST,DELETE,PATCH"
  --cors.credentials             Adds `Access-Control-Allow-Credentials` header.
  --compress, -z                 Serve gzip-compressed resources, where applicable.
  --compress.threshold <u>number</u>    Minimum response size in bytes to apply compression. Defaults to 1024 bytes.
  --rewrite, -r <u>expression</u> <u>...</u>   A list of URL rewrite rules. For each rule, separate the 'from' and 'to'
                                 routes with '->'. Whitespace surrounded the routes is ignored. E.g. '/from ->
                                 /to'.
  --blacklist <u>path</u> <u>...</u>           A list of routes to forbid, e.g. `--blacklist "/admin/(.*)" "(.*).php"`
  --no-conditional-get, -n       Disable Conditional-GET caching. Force-loads resources from disk each
                                 request.
  --spa, -s <u>file</u>                 Path to a Single Page App, e.g. app.html.
  --spa.asset-test <u>RegExp</u>        A regular expression to identify an asset file. Defaults to ".", meaning the
                                 server will only read from disk if the requested path contains a ".". This
                                 option is more efficient than `spa.asset-test-fs`.
  --spa.asset-test-fs            Use the filesystem to identify an asset file. If the file exists on disk,
                                 serve it else return the SPA. If specified, `spa.asset-test` will be ignored.
                                 This option is less efficient but more reliable than `spa.asset-test`.
  --directory, -d <u>path</u>           Root directory, defaults to the current directory.
  --static.maxage <u>number</u>         Cache max-age (in seconds) applied to all static resources served.
  --static.defer                 If true, serves after `await next`, allowing any downstream middleware to
                                 respond first.
  --static.index <u>path</u>            Default file name, defaults to `index.html`.
  --static.extensions <u>ext</u>        One or more default filename extensions. For example, if you set
                                 `--static.extensions html` and request `/page` then the server will look for
                                 both `page` and `page.html` on disk, serving the latter.
  --index.root <u>path</u>              Index root directory, defaults to --directory or the current directory.
  --index.hidden                 Show hidden files.
  --index.view <u>name</u>              Display mode, either `tiles` or `details`. Defaults to tiles.

<u>View options</u>

  --verbose, -v        Outputs a highly verbose JSON stream containing debug information. Intended
                       as a datasource for custom views.
  --verbose.include    One or more regular expressions describing which event keys to include in
                       verbose output. Implies --verbose.
  --verbose.exclude    One or more regular expressions describing which event keys to exclude from
                       verbose output. Implies --verbose.

<u>Misc Options</u>

  --help, -h               Print these usage instructions.
  --version                Print the version number.
  --config-file, -c <u>file</u>   Filename to retrieve stored config from. Defaults to "lws.config.js".
  --config                 Print the active config.
  --open, -o               Automatically open the default system browser.
  --default-stack          Print the default middleware stack. Any of these built-in middlewares are
                           available to use in a custom stack.

  Project home: <u>https://github.com/lwsjs/local-web-server</u>
</code></pre>