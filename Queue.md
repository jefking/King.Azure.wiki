## Initialize
```
var queue = new StorageQueue("Queue Name", "UseDevelopmentStorage=true");
await queue.CreateIfNotExists();
```
## Queue
```
await queue.Save(Message);
```
## Dequeue
### One
```
await queue.Get();
```
### Multiple
```
await queue.GetMany(32);
```