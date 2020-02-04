*NewPlugin returns a reference to a new Plugin object.*

#### Parameters

> host : string  
> &nbsp;&nbsp;The host to execute the Plugin on (defaults to "localhost").

> name : string  
> &nbsp;&nbsp;The name of the plugin.

> pluginFile : string  
> &nbsp;&nbsp;The path to the plugins executable file.

> port : string  
> &nbsp;&nbsp;The port number the RPC server should listen on.

#### Returns

> *Plugin  
> &nbsp;&nbsp;A reference to the Plugin object.

#### Example

```go
plugin = NewPlugin(
  host,
  name,
  pluginFile,
  fmt.Sprintf("%v", port),
)
```