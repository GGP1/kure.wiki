## File

By default Kure will read the file at `$HOME/.kure/kure.yaml` or the one specified in the `KURE_CONFIG` environment variable in case it is set. To change the file used, simply change the environment variable.

Paths inside it **MUST** be **absolute**.

*Formats supported*: JSON, TOML, YAML, HCL, envfile and Java properties. [Samples](https://github.com/GGP1/kure/tree/master/docs/configuration/samples).

#### Helpful commands
1.  [`kure config`](https://github.com/GGP1/kure/tree/master/docs/commands/config/config.md) -> Read current file
1.  [`kure config create`](https://github.com/GGP1/kure/tree/master/docs/commands/config/subcommands/create/create.md) -> Create a new file
1.  [`kure config edit`](https://github.com/GGP1/kure/tree/master/docs/commands/config/subcommands/edit/edit.md) -> Edit current file

### Keys

- [Argon2](#argon2)
  - [Memory](#memory)
  - [Iterations](#iterations)
  - [Threads](#threads)
- [Clipboard](#clipboard)
  - [Timeout](#timeout)
- [Database](#database)
  - [Path](#path)
- [Editor](#editor)
- [Keyfile](#keyfile)
  - [Use](#use)
  - [Path](#path)
- [Session](#session)
  - [Prefix](#prefix)
  - [Timeout](#timeout)

### Argon2

Once you stored records using one configuration **do not modify these parameters manually**, use [`kure restore argon2`](https://github.com/GGP1/kure/tree/master/docs/commands/restore/subcommands/argon2.md) command, it will re-encrypt every record with the parameters passed as flags.

If the stored records are encrypted with different argon2 values you won't have access to your information as the derived key won't match.

We recommend using the [`kure config argon2 test`](https://github.com/GGP1/kure/tree/master/docs/commands/config/subcommands/argon2/subcommands/test.md) command to adapt these parameters to your needs.

Execute the `kure config argon2` command to display the values under which the password encrypted the records
(useful when the parameters were changed unintentionally and you can't remember them).

#### Memory

Amount of memory the algorithm is allowed to use.
There is no "insecure" value for this parameter, though clearly the more memory the better.
The value is represented in kibibytes, 1 kibibyte = 1024 bytes.
Default is 1048576 kibibytes (1024 MB).

#### Iterations

Number of passes over the memory.
The running time depends linearly on this parameter.
Again, there is no "insecure" value.
Default is 1.

#### Threads

Number of threads running in parallel.
Default is the maximum number of logical CPUs usable.

---

### Clipboard
#### Timeout

Time until the clipboard is cleared after a record has been copied to it.
Set to "0s" or leave blank for no timeout.

---

### Database
#### Path

Path to the database file (if it doesn't exist, it will be created).
It must be absolute.

---

### Editor

Editor command, used when editing records.

---

### Keyfile
#### Use

Use a key file or not.

#### Path

The path to the key file may be specified or not, in case it's not, the user will be asked for it everytime he wants to access the database, in the other case the user has to input the password only.

---

### Session
#### Prefix

Text that precedes your commands.

#### Timeout

Time until the session is closed.
Set to "0s" or leave blank for no timeout.