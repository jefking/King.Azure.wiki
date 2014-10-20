## Initialize
```
var resources = new AzureStorageResources("UseDevelopmentStorage=true");
```
## Table
### Names
```
var tableNames = resources.TableNames();
```
### Tables
```
var tables = resources.Tables();
```
## Blob
### Names
```
var containerNames = resources.ContainerNames();
```
### Containers
```
var tables = resources.Containers();
```
## Queue
### Names
```
var queueNames = resources.QueueNames();
```
### Queues
```
var tables = resources.Queues();
```