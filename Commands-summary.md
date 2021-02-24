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
add <name> [-c custom] [-e exclude] [-i include] [-l length] [-L levels] [-r repeat] 
    phrase <name> [-e exclude] [-i include] [-l length] [-L list] [-s separator] 
```

---

### backup
```
backup [http] [path] [port] 
```

---

### card
```
card 
    add <name> 
    copy <name> [-c cvc] [-t timeout] 
    edit <name> [-i it] 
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
    argon2 
        test [-i iterations] [-m memory] [-t threads] 
    create [-p path] 
    edit 
```

---

### copy
```
copy <name> [-t timeout] [-u username] 
```

---

### edit
```
edit <name> [-i it] 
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
    mv <src> <dst> 
    rm <name> [-d dir] 
    touch <name> [-o overwrite] [-p path] 
```

---

### gen
```
gen [-c copy] [-e exclude] [-i include] [-l length] [-L levels] [-m mute] [-q qr] [-r repeat] 
    phrase [-c copy] [-e exclude] [-i include] [-l length] [-L list] [-m mute] [-q qr] [-s separator] 
```

---

### import
```
import <manager-name> [-e erase] [-p path] 
```

---

### it
```
it <command|flags|name> 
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

---