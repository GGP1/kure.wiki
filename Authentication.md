## Authentication

### Master password

**The user master password never touches the disk**, it's kept encrypted in-memory inside a protected buffer, see [memory security](memory-security) for more details. Also, passwords are never echoed when required and they are compared in constant-time. 

The user can opt to use a [key file](#key-file) or not, in case it's used, it will be appended to the master password before the [argon2id](#argon2) key derivation function.

The first time a user accesses the database, a 256-bit random key is encrypted and stored in the database. Every login after the registration, Kure will take the user credentials and try to decrypt the key, if the decryption is successful the user gets access. This key is known as the **authentication key** and it **isn't used to encrypt records** but for validating login attempts only.
 
> Remember: the stronger your master password, the harder it will be for the attacker to get access to your information.

### Argon2

Kure uses the [Argon2](https://github.com/P-H-C/phc-winner-argon2/blob/master/argon2-specs.pdf) (winner of the Password Hashing Competition in 2015) with the **id** version as the **key derivation function**, it uses a **32 byte salt** along with the master password and three parameters: [*memory*](#memory), [*iterations*](#iterations) and [*threads*](#threads). The final key is **256-bit** long.

When encrypting a record, the salt used by Argon2 is randomly generated and appended to the ciphertext, everytime the record is decrypted, the salt is extracted from the end of the ciphertext and used to derive the key. Meaning that every record is encrypted using a **unique** password (except when using the restore command).

#### Memory

Amount of memory the algorithm is allowed to use.
There is no "insecure" value for this parameter, though clearly the more memory the better.

The Argon2id variant with 1 iteration and maximum available memory is recommended as a default setting for all environments. This setting is secure against side-channel attacks and maximizes adversarial costs on dedicated bruteforce hardware.

> If one of the devices that will handle the database has 1GB of memory or less, we recommend setting the memory value to the half of that device RAM availability. Otherwise, default values should be fine.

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


### Key file

Key files are a [two-factor authentication](two-factor-authentication) method for the database, where the user is required not only to provide the correct password but also the path to the key file, which contains a **key** that is **combined with the password** to encrypt the records. Using a key file is **optional** as well as specifying the path to it in the configuration file (if it isn't specified, it will be requested every time you try to access the database).

> The key file should be as safe as possible and with a limited access. Preferably stored in an external device.


### Flow chart

<div align="center">
  <img src="https://user-images.githubusercontent.com/51374959/106999368-d140af80-6764-11eb-8a42-8fb298a7d2f3.png" />
</div>

#### Useful commands

- [kure config argon2 test](https://github.com/GGP1/kure/tree/master/docs/commands/config/subcommands/argon2/subcommands/test.md) to test argon2 performance on your machine.
- [kure config argon2](https://github.com/GGP1/kure/tree/master/docs/commands/config/subcommands/argon2/argon2.md) to see the values under which the password encrypted the records.
- [kure restore argon2](https://github.com/GGP1/kure/tree/master/docs/commands/restore/subcommands/argon2.md) to change the parameters used by argon2.
- [kure restore password](https://github.com/GGP1/kure/tree/master/docs/commands/restore/subcommands/password.md) to change the password.