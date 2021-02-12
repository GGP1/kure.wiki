## Docker 
```
docker run -it gastonpalomeque/kure sh
```

## Homebrew (Tap)
```
brew install GGP1/tap/kure
```

## Scoop
```
scoop bucket add GGP1 https://github.com/GGP1/scoop-bucket.git
scoop install GGP1/kure
```

or

```
scoop install https://raw.githubusercontent.com/GGP1/scoop-bucket/master/bucket/kure.json
```

## Pre-compiled binaries

Linux, macOS, BSD and Windows pre-compiled binaries can be found [here](https://github.com/GGP1/kure/releases).

## Compìle from source
```
git clone https://github.com/GGP1/kure
cd kure
make install OR go install -ldflags="-s -w" .
```