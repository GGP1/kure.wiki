## Commands summary

For further information about each each command, its flags and examples please visit the [commands folder](https://github.com/GGP1/kure/tree/master/docs/commands).

- [2fa](#2fa)
- [add](#add)
- [backup](#backup)
- [card](#card)
- [clear](#clear)
- [config](#config)
- [copy](#copy)
- [edit](#edit)
- [export](#export)
- [file](#file)
- [gen](#gen)
- [help](#help)
- [import](#import)
- [it](#it)
- [ls](#ls)
- [restore](#restore)
- [rm](#rm)
- [session](#session)
- [stats](#stats)


### 2fa

```
2fa <name> [-c copy] [-t timeout]
    add <name> [-d digits]
    rm <name>
```

---

### add
```
add <name> [-c custom] [-l length] [-L levels] [-i include] [-e exclude] [-r repeat]
    phrase <name> [-l length] [-s separator] [-i include] [-e exclude] [-L list]
```

---

### backup
```
backup [http] [port] [path]
```

---

### card
```
card
  add <name>
  copy <name> [-c cvc] [-t timeout]
  edit <name> [-e editor] [-s stdin]
  ls <name> [-f filter] [-q qr] [-s show]
  rm <name> [-d dir]
```

---

### clear
```
clear [-c clipboard] [-t terminal]
```

---

### config
```
config
  create [-e editor] [-p path]
  edit [-e editor]
  argon2
    test [-i iterations] [-m memory] [-t threads]
```

---

### copy
```
copy <name> [-t timeout] [-u username]
```

---

### edit 
```
edit <name> [-e editor] [-s stdin]
```

---

### export
```
export <manager-name> [-p path]
```

---

### file
```
file
  add <name> [-i ignore] [-n note] [-p path] [-s semaphore]
  cat <name> [-c copy]
  edit <name> [-e editor]
  ls <name> [-f filter]
  mv <old-name> <new-name>
  rm <name> [-d dir]
  touch <name> [-o overwrite] [-p path]
```

---

### gen
```
gen [-c copy] [-l length] [-L levels] [-i include] [-e exclude] [-m mute] [-r repeat] [-q qr]
    phrase [-c copy] [-l length] [-s separator] [-i include] [-e exclude] [-m mute] [list] [-q qr]
```

---

### help
```
help
```

---

### import
```
import <manager-name> [-e erase] [-p path]
```

---

### it
```
it <commands|flags|name>
```

---

### ls
```
ls <name> [-f filter] [-q qr] [-s show]
```

---

### restore
```
restore
```

---

### rm
```
rm <name> [-d dir]
```

---

### session
```
session [-p prefix] [-t timeout]
```

---

### stats 
```
stats
```