[HTTP Conditional Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Conditional_requests) are enabled by default (via [lws-conditional-get](https://github.com/lwsjs/conditional-get)), providing a significant performance boost on the serving of static files. 

You can disable this feature with `--no-conditional-get`.

```
$ ws --no-conditional-get
```
