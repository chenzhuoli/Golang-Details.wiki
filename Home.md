交叉编译：CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build
govendor生成：govendor init; govendor add +external