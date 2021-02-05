
## Configuration

Out-of-the-box Kure needs no configuration. It sets default values, creates the configuration file and the database at:

- **Linux, BSD**: `$HOME/.kure`
- **Darwin**: `$HOME/.kure` or `/.kure`
- **Windows**: `%USERPROFILE%/.kure`
- **Plan9**: `$home/.kure`

However, you may want to store the configuration file elsewhere or use a different one, this can be done by setting the path to it in the `KURE_CONFIG` environment variable.

Moving forward to the configuration file itself, in it we can specify the clipboard and session timeouts, the location of the database (if it doesn't exist it will be automatically created), the argon2 parameters, the editor used and wether or not a keyfile is required. Head over [configuration](https://github.com/GGP1/kure/tree/master/docs/configuration/configuration.md) for further details.

> Paths inside the file must be **absolute**.

*Formats supported*: JSON, TOML, YAML, HCL, envfile and Java properties. [Samples](https://github.com/GGP1/kure/tree/master/docs/configuration/samples).