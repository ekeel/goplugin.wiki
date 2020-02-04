*Dial connects the RPC client to the running server (running plugin executable).*

#### Returns

> response : string  
> &nbsp;&nbsp;The string, preferably JSON, representation of the response.

> error  
> &nbsp;&nbsp;An error object.

#### Example

```go
response, err := plug.Call("Listener.ExecuteV2", "{\"woot\": \"woot\"}")
	if err != nil {
		log.Fatal(err)
	}

	log.Println(response)
```