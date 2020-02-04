*Invoke starts the plugin server, dials the plugin server, and calls a plugin server function.*

#### Returns

> response : string  
> &nbsp;&nbsp;The string, preferably JSON, representation of the response.

> error  
> &nbsp;&nbsp;An error object.

#### Example

```go
response, err := plug.Invoke("Listener.ExecuteV2", "{\"woot\": \"woot\"}")
	if err != nil {
		log.Fatal(err)
	}

	log.Println(response)
```