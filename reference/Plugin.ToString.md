*ToString returns the string representation of the Plugin object.*

#### Returns

> error  
> &nbsp;&nbsp;An error object.

#### Example

```go
plug, _ := goplugin.Load("C:/tmp/testplugin.exe")

log.Print(plug.ToString())
```