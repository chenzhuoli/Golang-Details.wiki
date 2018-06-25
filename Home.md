交叉编译：CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build

govendor生成：govendor init; govendor add +external

一句话搭建http服务：

http.Handle("/args", http.HandlerFunc(ArgServer))

func ArgServer(w http.ResponseWriter, req *http.Request) {
    fmt.Fprintln(w, os.Args)
}

goroutine并行执行的条件：必须通过设置GOMAXPROCS环境变量或者导入runtime包并调用runtime.GOMAXPROCS(NCPU), 来告诉Go的运行时系统最大并行执行的Goroutine数目。可以通过runtime.NumCPU()获得当前运行系统的逻辑核数。
