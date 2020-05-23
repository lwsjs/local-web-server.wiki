## Local targets

The syntax is:

```
$ ws --rewrite '<source route> -> <destination route>'
```

For example, your application requested `/css/style.css` but you'd like to serve `/css/new-theme.css` instead. 

```sh
$ ws --rewrite '/css/style.css -> /css/new-theme.css'
```

Re-route any stylesheet under `/css/` to `/build/css/`. Routes are specified using [path-to-regexp v3](https://github.com/pillarjs/path-to-regexp#parameters) routing syntax. This syntax is virtually identical to [Express v4 routing syntax](https://expressjs.com/en/guide/routing.html) except for wildcard expressions, which should be written as `(.*)` instead of `*`.

```sh
$ ws --rewrite '/css/:stylesheet -> /build/css/:stylesheet'
```

Re-route the entire directory structure under `/css/` to `/build/css/` (this rewrites `/css/a` as `/build/css/a`, `/css/a/b/c` as `/build/css/a/b/c` etc.). In the replace expression, use `$1`, `$2` etc to replace each matched group.

```sh
$ ws --rewrite '/css/(.*) -> /build/css/$1'
```

## Remote targets

If the `to` URL contains a remote host, local-web-server will act as a proxy fetching and responding with the remote resource.

Mount the npm registry locally:
```sh
$ ws --rewrite '/npm/(.*) -> http://registry.npmjs.org/$1'
```

Map local requests for repo data to the Github API:
```sh
$ ws --rewrite '/:user/repos/:name -> https://api.github.com/repos/:user/:name'
```

## Multiple rules

To specify multiple rules on the command line you can supply either a list of values:

```
$ ws --rewrite '.xhtml -> .html' '/posts/:id -> /data/:id.json'
```

Or set the `--rewrite` option multiple times. Both have the same effect.

```
$ ws --rewrite '.xhtml -> .html' --log.format stats --rewrite '/posts/:id -> /data/:id.json'
```

## Usage in stored config

Rewrite rules should be stored in the config file as an array of `{ from: string, to: string }` objects.

```js
module.exports = {
  rewrite: [
    { from: "/css/(.*)", "to": "/build/styles/$1" },
    { from: "/:user/repos/:name", "to": "https://api.github.com/repos/:user/:name" }
  ]
}
```

You could vary which backend API service is queried based on environment variable.

```js
let server = 'dev-api'

if (process.env.ENV === 'STAGING') {
  server = 'staging-api'
} else if (process.env.ENV === 'PROD') {
  server = 'api'
}

module.exports = {
  rewrite: [
    { from: "/v1/(.*)", "to": `https://${server}.example.com/v1/$1` }
  ]
}
```

## Verbose output

To filter the verbose output to show only rewrite activity, set `--verbose.include middleware.rewrite`.

```
$ ws --rewrite '/posts/:id -> /data/:id.json' --verbose.include middleware.rewrite
{
  'middleware.rewrite.config': { rewrite: [ { from: '/posts/:id', to: '/data/:id.json' } ] }
}
```

Now, when you make requests e.g...

```
$ curl http://127.0.0.1:8000/posts/10
```

...you will see a JSON stream of debug information output from the server.

```
{
  'middleware.rewrite.local': { from: '/posts/10', to: '/data/10.json' }
}
```

## Debugging

The lws-rewrite package includes a trivial command-line tool for testing rewrite rules. Test an individual rule using this command structure:

```
$ npx lws-rewrite <from> <to> <url>
```

### Examples

_Note: Windows users may need to use double instead of single quotes._  

Test a rule rewriting a local path (containing one [named parameter](https://github.com/pillarjs/path-to-regexp#named-parameters)) to a remote server.

```
$ npx lws-rewrite '/npm/:pkg' 'https://npmjs.org/package/:pkg' '/npm/renamer'
https://npmjs.org/package/renamer
```

Test a rule rewriting requests for files in the the `/css/` folder to the `/dist/css/` folder.

```
$ npx lws-rewrite '/css/(.*)' '/dist/css/$1' '/css/styles.css'
/dist/css/styles.css
```

If the supplied url does not match the rule it remains unmodified.

```
$ npx lws-rewrite '/css/(.*)' '/dist/css/$1' 'public/css/styles.css'
public/css/styles.css
```

Optional: add `lws-rewrite` to the dependency tree (if not already present) to speed up npx commands.

```
$ npm install --save-dev lws-rewrite
```