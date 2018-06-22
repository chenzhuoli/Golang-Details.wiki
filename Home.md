交叉编译：CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build

govendor生成：govendor init; govendor add +external

一句话搭建http服务：

http.Handle("/args", http.HandlerFunc(ArgServer))

func ArgServer(w http.ResponseWriter, req *http.Request) {
    fmt.Fprintln(w, os.Args)
}