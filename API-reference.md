<a name="module_lws"></a>

## lws

* [lws](#module_lws)
    * [Lws](#exp_module_lws--Lws) ⏏
        * [.server](#module_lws--Lws.Lws+server) : <code>HTTPServer</code> \| <code>HTTPSServer</code>
        * [.launch([options])](#module_lws--Lws+launch)

<a name="exp_module_lws--Lws"></a>

### Lws ⏏
**Kind**: Exported class  
<a name="module_lws--Lws.Lws+server"></a>

#### lws.server : <code>HTTPServer</code> \| <code>HTTPSServer</code>
Server instance.

**Kind**: instance property of [<code>Lws</code>](#exp_module_lws--Lws)  
<a name="module_lws--Lws+launch"></a>

#### lws.launch([options])
Launch a server.

**Kind**: instance method of [<code>Lws</code>](#exp_module_lws--Lws)  

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>object</code> | Server options |
| [options.port] | <code>number</code> | Port |
| [options.hostname] | <code>string</code> | The hostname (or IP address) to listen on. Defaults to 0.0.0.0. |
| [options.configFile] | <code>string</code> | Config file, defaults to 'lws.config.js'. |
| [options.stack] | <code>Array.&lt;string&gt;</code> \| <code>Array.&lt;Features&gt;</code> | Array of feature classes, or filenames of modules exporting a feature class. |
| [options.moduleDir] | <code>Array.&lt;string&gt;</code> | One or more directories to search for feature modules. |
| [options.https] | <code>boolean</code> | Enable HTTPS using a built-in key and cert, registered to the domain 127.0.0.1. |
| [options.key] | <code>string</code> | SSL key. Supply along with --cert to launch a https server. |
| [options.cert] | <code>string</code> | SSL cert. Supply along with --key to launch a https server. |

