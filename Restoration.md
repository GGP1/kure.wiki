## Restoration

> **Important**: on interrupt/exit signals the process will end only after all transactions finished.

The database can be restored using different **argon2 parameters** or a **new password**.

Every record is decrypted and deleted with the old configuration and re-created with the new one.