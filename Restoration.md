The database can be restored using the `kure restore` command. The user will be asked to provide new authentication parameters. Every record is decrypted and deleted with the old configuration and re-created with the new one.

**Important**: on interrupt signals the database will finish all the remaining transactions before closing the connection.

> *Warning*: all the records will be stored in memory during the process, restoring a big set of them can cause an OOM
error. In these cases it's preferred to create a database with new credentials and use kure commands to write and r
ead the data from the filesystem.