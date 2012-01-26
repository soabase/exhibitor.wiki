Exhibitor relies on a few shared configuration values. These values are mutable: i.e. you can use the Exhibitor Gui to change the values and all instances in the ensemble will get the updated values. Possible methods of implementing this are:

* Shared files
* Database
* Puppet
* Chef

Exhibitor comes bundled with a file based and JDBC based implementations. 

