### Initialize
```
var container = new Container("Data", "UseDevelopmentStorage=true");
await container.CreateIfNotExists();
```
## Model
### Save to Blob (as JSON)
```
var model = new object();
await container.Save("Model", model);
```
### Get
```
await container.Get<object>("Model");
```
## Bytes
### Save to Blob
```
var bytes = new byte[];
await container.Save("Binary", bytes);
```
### Get
```
await container.Get("Binary");
```