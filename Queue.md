## Initialize
```
var queue = new StorageQueue(Queue", "UseDevelopmentStorage=true");
await queue.CreateIfNotExists();
```
Queue Message
```
await queue.Save(Message);
```
Dequeue Message
```
await queue.Get();
```