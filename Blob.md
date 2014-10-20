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
### Save
```
var bytes = new byte[];
await container.Save("Binary", bytes);
```
### Get
```
await container.Get("Binary");
```
## Text
### Save
```
var text = "some string";
await container.Save("Text", text);
```
### Get
```
await container.GetText("Text");
```