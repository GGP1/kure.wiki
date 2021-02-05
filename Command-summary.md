## Command summary

- [2FA](#2fa)
- [2FA](#2fa)
- [2FA](#2fa)


### 2FA

```
2fa <name> [-c copy] [-t timeout]
    add <name> [-d digits]
    rm <name>
```

### Add
```
add <name> [-c custom] [-l length] [-L levels] [-i include] [-e exclude] [-r repeat]
    phrase <name> [-l length] [-s separator] [-i include] [-e exclude] [-L list]
```

### Backup
```
backup [http] [port] [path]
```

### Card
```
card
  copy <name> [-c cvc] [-t timeout]
  create <name>
  ls <name> [-f filter] [-q qr] [-s show]
  rm <name> [-d dir]
```

### Clear
```
clear [-c clipboard] [-t terminal]
```

### Config
```
config
  create [-e editor] [-p path]
  edit [-e editor]
  argon2
    test [-i iterations] [-m memory] [-t threads]
```

### Copy
```
copy <name> [-t timeout] [-u username]
```

### Edit 
```
edit <name> [-e editor]
```

### Export
```
export <manager-name> [-p path]
```

### File
```
file
  add <name> [-i ignore] [-n note] [-p path] [-s semaphore]
  cat <name> [-c copy]
  ls <name> [-f filter]
  mv <old-name> <new-name>
  rm <name> [-d dir]
  touch <name> [-o overwrite] [-p path]
```

### Gen
```
gen [-c copy] [-l length] [-f format] [-i include] [-e exclude] [-r repeat] [-q qr]
    phrase [-c copy] [-l length] [-s separator] [-i include] [-e exclude] [list] [-q qr]
```

### Help
```
help
```

### Import
```
import <manager-name> [-d delete] [-p path]
```

### Ls
```
ls <name> [-f filter] [-q qr] [-s show]
```

### Restore
```
restore
  argon2 [-i iterations] [-m memory] [-t threads]
  password
```

### Rm
```
rm <name> [-d dir]
```

### Session
```
session [-p prefix] [-t timeout]
```

### Stats 
```
stats
```