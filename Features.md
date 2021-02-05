## Features

- **Cross-Platform:** Linux, macOS, BSD, Plan9 and Windows supported.
- **Offline:** Data is handled locally, no connection is established with 3rd parties.
- **Secure:** Records encryption is done using the **AES** (Advanced Encryption Standard) symmetric block cipher along with the **GCM** (Galois/Counter Mode) and a **256-bit** key. Furthermore, the user's master password is **never** stored on disk, it's encrypted and temporarily kept **in-memory** inside a protected buffer, decrypted when it's required and destroyed immediately after it. The key derivation function used is Argon2 with the **id** version.
- **Easy to use:** Extremely intuitive and does not require advanced technical skills.
- **Portable:** Both Kure and the database compile to binary files and they can be easily carried around in an external device.
- **Multiple formats:** Entries, bank cards and files of any type.