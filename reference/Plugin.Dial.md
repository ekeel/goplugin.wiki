*Dial connects the RPC client to the running server (running plugin executable).*

#### Returns

> error  
> &nbsp;&nbsp;An error object.

#### Example

```go
plug, _ := goplugin.Load("C:/tmp/testplugin.exe")

_ = plug.Dial()
```