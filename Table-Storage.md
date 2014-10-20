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
### Entities
```
var entities = new List<TableEntity>();
await table.InsertOrReplace(entities);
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
### Partition
```
table.QueryByPartition<Model>("partition");
```
### Row
```
table.QueryByRow<Model>("key");
```
### Generic
```
table.Query<Model>(new TableQuery<Model>());
```