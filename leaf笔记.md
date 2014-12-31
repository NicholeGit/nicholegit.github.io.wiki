* 有没有像pomelo支持远程调用的内部实现
* [leaf git地址](https://github.com/name5566/leaf)
******************************************
#### 总结
- 网络分 2 层，第一层把消息解析出一个一个的消息包，就是 msg 这一层，更高层就是把每个消息解析成具体的逻辑上使用的对象，就是 protobuf 或者 json 了

#### recordfile
读配置文件
tag为“index”为索引，可以设置多个索引，然后按顺序给结构体赋值
例如
```go```
    type Record struct {
            // index 0
            IndexInt int "index"
            Number   int32
            // index 1
            IndexStr string "index"
            Str      string
    }
```
配置文件如下:
```text```
数字索引	数字类型	字符串索引	字符串类型
1	0	one	knife
2	0	two	cat
3	0	three	book
```

******************************************
#### TCP
- server
	1. 	TCPServer创建
```go```
    m.server = &network.TCPServer{
                Addr:            ":8000",
                MaxConnNum:      10000,
                PendingWriteNum: 100,
                NewAgent:        newAgent,
	}
```
	1. newAgent创建每个链接的实例,必须实现以下接口
```go```
    type Agent interface {
			Run()
			OnClose()
	}
```
	1. 需要调用m.server.Start()来运行，会调用agent.Run() 
	1. Run必须是一个for在里面做消息循环
```go```
    func (a *Agent) Run() {
            for {
                data, err := a.conn.ReadMsg()
                if err != nil {
                    log.Debug("Network error: %v", err)
                    break
                }

                // dispatch the msg
                echo.R.Call0("echo", a.conn, data)
            }
}
```
- client
	1. 与server使用差不多，但是内部实现的时候多了一个dial（主动链接服务器）。
******************************************
#### 作为一个Module必须实现这个接口，然后每个module都会作为一个goroutine运行
```go```
    type Module interface {
            OnInit()
            OnDestroy()
            Run(closeSig chan bool)
        }
```
#### 通过这样来建立channel来进行传值
- callrouter 是用于 goroutine 之间通讯。函数可以多参数返回 比如
```go```
		r.Def("add", func(args []interface{}) []interface{} {
			num1 := args[0].(int)
			num2 := args[1].(int)
			return []interface{}{num1, num2, num2+num1}
		})
```
详细实例[example_test.go](https://github.com/name5566/leaf/blob/master/util/example_test.go)
* 定义
```go```
	var R = util.NewCallRouter(10000)
```
* 设置处理函数
```go```
	echo.R.Def("echo", func(args []interface{}) {
		conn := args[0].(*network.TCPConn)
		data := args[1].([]byte)
		conn.WriteMsg(data)
	})
```
* 在run中处理
```go```
	func (m *Module) Run(closeSig chan bool) {
		for {
			select {
			case <-closeSig:
				return
			case ci := <-echo.R.Chan():
				echo.R.Route(ci)
			}
		}
	}
```
* 别的模块调用
```go```
	echo.R.Call0("echo", a.conn, data)
```

***
