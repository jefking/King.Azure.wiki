```
var resources = new AzureStorageResources("UseDevelopmentStorage=true");
var tableNames = resources.TableNames();
```
```
var resources = new AzureStorageResources("UseDevelopmentStorage=true");
var containerNames = resources.ContainerNames();
```
```
var resources = new AzureStorageResources("UseDevelopmentStorage=true");
var queueNames = resources.QueueNames();
```