Create
```
var container = new Container("Data", "UseDevelopmentStorage=true");
await container.CreateIfNotExists();
```
Save Model to Blob (as JSON)
```
var model = new object();
await container.Save("Model", model);
```
Get Model
```
await container.Get<object>("Model");
```
Save bytes to Blob
```
var bytes = new byte[];
await container.Save("Binary", bytes);
```
Get Bytes
```
await container.Get("Binary");
```