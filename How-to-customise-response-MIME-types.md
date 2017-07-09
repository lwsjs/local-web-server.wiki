This middleware enables you to override the default mime-type returned with any static resource served.

To override the default mappings, set a `mime` property in the stored config. This value is passed directly to [mime.define()](https://github.com/broofa/node-mime#mimedefine). Example:

```js
module.exports = {
  mime: {
    'text/plain': [ 'php', 'pl' ]
  }
}
```
