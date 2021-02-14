### Pre-compiled binaries

Linux, macOS, BSD and Windows pre-compiled binaries can be found [here](https://github.com/GGP1/kure/releases).

### Homebrew (Tap)
```
brew install GGP1/tap/kure
```

### Scoop
```
scoop bucket add GGP1 https://github.com/GGP1/scoop-bucket.git
scoop install GGP1/kure
```

or

```
scoop install https://raw.githubusercontent.com/GGP1/scoop-bucket/master/bucket/kure.json
```

### Docker
> The image doesn't have an X server installed and hence, clipboard utilities are not available. Apart from that, everything works as expected.
```
docker run -it gastonpalomeque/kure sh
```

### Compìle from source
Requires Go to be [installed](https://golang.org/doc/install).
```
git clone https://github.com/GGP1/kure
cd kure
make install OR go install -ldflags="-s -w" .
```