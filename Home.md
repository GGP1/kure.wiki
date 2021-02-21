# Kure

Kure is a free and open-source password manager for the command-line.

This project aims to offer the best experience when operating with sensitive data on the command-line. Kure provides a feature-rich interface as well as being secure, simple and reliable. It does not trust 3rd parties and it is designed for individuals, giving them full control over their information.

## Features

- **Cross-Platform:** Linux, macOS, BSD, Plan9 and Windows supported.
- **Offline:** Data is handled locally, no connection is established with 3rd parties.
- **Secure:** Each record is encrypted using **AES-GCM 256-bit** and a **unique** password. Furthermore, the user's master password is **never** stored on disk, it's encrypted and temporarily kept **in-memory** inside a protected buffer, decrypted when it's required and destroyed immediately after it. The key derivation function used is Argon2 with the **id** version.
- **Easy to use:** Extremely intuitive and does not require advanced technical skills.
- **Portable:** Both Kure and the database compile to binary files and they can be easily carried around in an external device.
- **Multiple formats:** Entries, bank cards and files of any type.

## Overview

![OverviewGIF](https://user-images.githubusercontent.com/51374959/108614611-c62f8580-73da-11eb-91c3-df617814dd36.gif)