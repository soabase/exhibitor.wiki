Exhibitor is written as a REST application with a UI written to that REST API. Therefore, all features of Exhibitor can be controlled programmatically via REST if needed.

h3. Entities
Exhibitor uses a number of custom entities in its APIs. All entities are received and/or returned as JSON.

h3. API Groups

The API is broken into a few groups:

|UI|APIs used to determine how to present the UI and to handle UI interactions|
|Cluster|APIs for dealing with the ZooKeeper ensemble|
|Config|APIs to manage the [Shared Configuration]|
|Index|APIs to manage the backup/restore/indexing of the ZooKeeper transaction logs|

