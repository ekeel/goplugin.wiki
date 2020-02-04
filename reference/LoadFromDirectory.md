*LoadFromDirectory finds all executables in a directory and generates Plugins for each one.*

#### Parameters

> directory : string  
> &nbsp;&nbsp;The path to the directory containing the plugins.

#### Returns

> plugins : map[string]*Plugin  
> &nbsp;&nbsp;A map of plugin references accessible by plugin name.

> err : error  
> &nbsp;&nbsp;An error object.

#### Example

```go
plugins, err := goplugin.LoadFromDirectory("C:/tmp/plugins")
if err != nil {
  log.Fatal(err)
}
```