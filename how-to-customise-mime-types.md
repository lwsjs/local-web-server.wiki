By default, a request for a static resource with the file extension `.php` will return a response with a `Content-Type` value of `application/x-httpd-php`. This middleware enables you to override the default mime-type-file-extension mapping.


To configure additional mime-type mappings or override the defaults, set a `mime` property in the stored config. This value is passed directly to [mime.define()](https://github.com/broofa/node-mime#mimedefine). Example:

```js
{
  mime: {
    'text/plain': [ 'php', 'pl' ]
  }
}
```
