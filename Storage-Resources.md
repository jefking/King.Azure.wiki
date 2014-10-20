## Initialize
```
var resources = new AzureStorageResources("UseDevelopmentStorage=true");
```
## Table
### Names
```
var tableNames = resources.TableNames();
```
## Blob
### Names
```
var containerNames = resources.ContainerNames();
```
## Queue
### Names
```
var queueNames = resources.QueueNames();
```