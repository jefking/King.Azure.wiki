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
### Dictionaries
```
var dictionaries = new List<IDictionary<string, object>>();
await table.InsertOrReplace(dictionaries);
```
## Query
### Partition & Row
```
await table.QueryByPartitionAndRow<Model>("partition", "key");
```
### Partition
```
await table.QueryByPartition<Model>("partition");
```
### Row
```
await table.QueryByRow<Model>("key");
```
### Generic
```
await table.Query<Model>(new TableQuery<Model>());
```