The [travis script](https://github.com/quarnster/completion/blob/master/.travis.yml) will outline the gist of it, but something like:

```
go get -u -d github.com/quarnster/completion
cd `go env GOPATH`/src/github.com/quarnster/completion/build
make
./completion install -st
```

might work.