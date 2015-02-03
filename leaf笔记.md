- [leaf git地址](https://github.com/name5566/leaf)

*******************************************
#### 总结
- 网络分 2 层，第一层把消息解析出一个一个的消息包，就是 msg 这一层，更高层就是把每个消息解析成具体的逻辑上使用的对象，就是 protobuf 或者 json 了

#### go
- 注意这个包为了避免与golang中的关键字`go`冲突，包名叫`g`。
这个包解决go func() { ... } 函数被执行完，我们是不知道的，但是有 Go 就可以知道。实际上，具体的用途是，我们在一个模块中，存在某一些非常耗时间的工作，比如说用户上线，需要先读取数据库，然后通知模块，等等，这一些，我们就可以通过 Go 来异步完成，然后最后得到完成的通知。
例如：
```text```
    Go(func() {
      // 读取数据库
      // 通知模块 A,并且等待 A 回复
      // 通知 B 并等待
    }, func() {
      // 这里，Go 异步调用执行完成了
      // 用户登录成功了
    })
```
使用：
```go```
	d.Go(func() {
		fmt.Println("1 + 1 = ?")
		res = 1 + 1
	}, func() {
		fmt.Println(res)
	})		//第一个函数在新的goroutine中运行

	d.Cb(<-d.ChanCb)	//当第一个函数运行完成后d.ChanCb得到相应，处理第二个函数
    
    d.Close()	//运行chanCb（channel）中所有函数
```
******************************************
#### timer
- 一个定时包，到达定时时间后，在主goroutine中调用(<-d.ChanTimer).Cb()来处理定时函数。
使用：
```go```
	d := timer.NewDispatcher(10)  //设置多个定时器

	// timer 1
	d.AfterFunc(1, func() {
		fmt.Println("My name is Leaf")
	})

	// timer 2
	t := d.AfterFunc(1, func() {
		fmt.Println("will not print")
	})
	t.Stop()	//停止一个定时器

	// dispatch
	(<-d.ChanTimer).Cb()
```
******************************************
#### recordfile
- 读配置文件
tag为“index”为索引，可以设置多个索引（每个索引之间相互独立），然后按顺序给结构体赋值。支持数字、字符串、数组、嵌套数组、变长数组、结构体类型。
例如
```go```
	type Record struct {
		// index 0
		IndexInt int "index"
		// index 1
		IndexStr string "index"
		_Number  int32
		Str      string
		Arr1     [2]int
		Arr2     [3][2]int
		Arr3     []int
		St       struct {
			Name string "name"
			Num  int    "num"
		}
	}
```
配置文件如下:
```text```
数字索引	字符串索引	数字类型	字符串类型	数组类型	嵌套数组	变长数组	结构体类型
1	one	0	knife	[1, 2]	[[0,1], [1,2], [2,3]]	[1, 2, 3]	{"name": "name5566", "num": 1}
2	two	0	cat	[3, 4]	[[1,2], [2,3], [3,4]]	[4, 5]	{"name": "name5566", "num": 2}
3	three	0	book	[5, 6]	[[2,3], [3,4], [4,5]]	[6]	{"name": "name5566", "num": 3}
```
******************************************
#### TCP
- server
	1. TCPServer创建
```go```
    m.server = &network.TCPServer{
                Addr:            ":8000",
                MaxConnNum:      10000,
                PendingWriteNum: 100,
                NewAgent:        newAgent,
	}
```
	2. newAgent创建每个链接的实例,必须实现以下接口
```go```
    type Agent interface {
			Run()
			OnClose()
	}
```
	3. 需要调用m.server.Start()来运行，会调用agent.Run() 
	4. Run必须是一个for在里面做消息循环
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
#### Module
作为一个Module必须实现这个接口，然后每个module都会作为一个goroutine运行
```go```
    type Module interface {
            OnInit()
            OnDestroy()
            Run(closeSig chan bool)
        }
```
```go```
type Skeleton struct {
	GoLen              int
	TimerDispatcherLen int
	ChanRPCServer      *chanrpc.Server
	g                  *g.Go
	dispatcher         *timer.Dispatcher
	server             *chanrpc.Server
}
```

chanrpcserver 是外面传进来的。用于其他模块和它通讯的。
skeleton 管理了 leaf 的各个组建，但是实际上，某个模块可能值需要其中一个组建。这时候就可以设置 GoLen = 0 表示不用 Go，设置 TimerDispatcherLen = 0 表示不用 timer 设置 ChanRPCServer = nil 表示不用chanrpcserver
ChanRPCServer 和 server 是同一个东西。
server 内部使用。


#### 通过这样来建立channel来进行传值
- callrouter 是用于 goroutine 之间通讯。函数可以多参数返回 比如
```go```
		r.Def("add", func(args []interface{}) []interface{} {
			num1 := args[0].(int)
			num2 := args[1].(int)
			return []interface{}{num1, num2, num2+num1}
		})
```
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