Get Table Storage
```
var resources = new AzureStorageResources("UseDevelopmentStorage=true");
var tableNames = resources.TableNames();
```
Get Blob Storage
```
var resources = new AzureStorageResources("UseDevelopmentStorage=true");
var containerNames = resources.ContainerNames();
```
Get Queue
```
var resources = new AzureStorageResources("UseDevelopmentStorage=true");
var queueNames = resources.QueueNames();
```