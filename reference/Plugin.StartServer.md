*StartServer starts the related RPC plugin server.*

#### Returns

> error  
> &nbsp;&nbsp;An error object.

#### Example

```go
plug, _ := goplugin.Load("C:/tmp/testplugin.exe")

_ = plug.StartServer()
```