## Interactive prompt


![IT](https://user-images.githubusercontent.com/51374959/107423557-37c62480-6afb-11eb-813e-4701068e6be7.gif)

The `kure it` command behaves depending on the arguments received, it requests the missing information.

Given | Request
------------ | -------------
command | flags and name    
command and flags | name              
name | command and flags 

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
