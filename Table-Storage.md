## Initialize
```
var table = new TableStorage("Table", "UseDevelopmentStorage=true");
await table.CreateIfNotExists();
```
## Store
### Entity
```
var entity = new TableEntity();
await table.Insert(entity);
```
### Dictionary
```
var entity = new Dictionary<string, object>();
entity.Add("PartitionKey", "MyPartition");
entity.Add("RowKey", "MyRow");
entity.Add("CustomValue", Guid.NewGuid());
await storage.InsertOrReplace(entity);
```
## Query
### Partition & Row
```
table.QueryByPartitionAndRow<Model>("partition", "key");
```
### Query by Partition
```
table.QueryByPartition<Model>("partition");
```
### Query by Row
```
table.QueryByRow<Model>("key");
```