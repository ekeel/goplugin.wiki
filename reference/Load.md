*Load generates a Plugin object for a single executable.*

#### Parameters

> pluginFile : string    
> &nbsp;&nbsp;The path to the executable plugin file.

#### Returns

> plugin : *Plugin  
> &nbsp;&nbsp;A plugin reference.

> err : error  
> &nbsp;&nbsp;An error object.

#### Example

```go
plug, err := goplugin.Load("C:/tmp/testplugin.exe")
if err != nil {
  log.Fatal(err)
}
```