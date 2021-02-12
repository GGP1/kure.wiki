Kure's database is a mantained fork of Bolt ([bbolt](https://github.com/etcd-io/bbolt)), a **key-value** store that provides an ordered map, which allows easy access and lookup. All collections of key/value pairs are stored in **buckets** within which all keys must be **unique**. Bolt compiles to a single binary.

Five buckets are used, one for each type of object and one for storing the authentication parameters. There can't be more than one key with the same name within a bucket, the user will receive an error when trying to create a record with an already used name.

> Even on exit, the database will finish all the remaining transactions before closing the connection.

### Restoration

> **Important**: on interrupt/exit signals the process will end only after all transactions finished.

The database can be restored with the [`kure restore`](https://github.com/GGP1/kure/blob/master/docs/commands/restore.md) command using different **argon2 parameters** or a **new password**.

Every record is decrypted and deleted with the old configuration and re-created with the new one.