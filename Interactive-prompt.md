## Interactive prompt

`kure it` command starts an interactive prompt that behaves depending on the arguments received, it requests the missing information.

Given | Request
------------ | -------------
command | flags and name    
command and flags | name              
name | command and flags 

### Demo

![It](https://user-images.githubusercontent.com/51374959/107427179-e3717380-6aff-11eb-8440-79c71dad4b1d.gif)

#### Examples

No arguments
```
kure it
```

Command without flags:
```
kure it ls
```

Command with flags:
```
kure it ls -s -q
```

Name:
```
kure sample
```
