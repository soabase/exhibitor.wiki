Exhibitor relies on [Shared Configuration] and comes bundled with two potential implementations: Filesystem-based and S3-based. You should choose one of these or write your own.

h3. S3
The S3 Config provider is implemented by <code>S3ConfigProvider</code>. You pass an instance of this to the Exhibitor constructor. It takes three arguments:
* S3ClientFactory - you should use <code>S3ClientFactoryImpl</code> unless you have special needs
* S3Credential - the AWS access key and id
* S3ConfigArguments - the S3 bucket name and key to store the config

h3. Filesystem
If you use <code>FileSystemConfigProvider</code> you should have a shared directory in your system. <code>FileSystemConfigProvider</code> uses I/O locks to manage the shared file.
