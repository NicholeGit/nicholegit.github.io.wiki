- [link地址](https://github.com/funny/link)

#### channel应用技巧
- channel出现满时的处理
```go
    func (session *Session) AsyncSend(message Message, timeout time.Duration) AsyncWork {
        c := make(chan error, 1)
        if session.IsClosed() {
            c <- SendToClosedError
        } else {
            select {
            case session.asyncSendChan <- asyncMessage{c, message}: 	//发信息到异步发送队列
            default:
                if timeout == 0 {
                    session.Close()
                    c <- AsyncSendTimeoutError
                } else {
                    go func() {//在发送channel堵塞的时候调用，在另外一个goroutine中五秒中等待，如果asyncSendBufferChan还是满的就报错退出
                        select {
                        case session.asyncSendChan <- asyncMessage{c, message}:
                        case <-session.closeChan:
                            c <- SendToClosedError
                        case <-time.After(timeout):
                            session.Close()
                            c <- AsyncSendTimeoutError
                        }
                    }()
                }
            }
        }
        return AsyncWork{c}
    }
```

#### 给net.Conn增加读缓存
使用golang的封装特性来模拟继承的效果
```go
    type bufferConn struct {
        net.Conn
        reader *bufio.Reader
    }
    func newBufferConn(conn net.Conn, readBufferSize int) *bufferConn {
        return &bufferConn{
            conn,
            //bufio.NewReaderSize使用包装模式给conn增加个缓存（reader）
            bufio.NewReaderSize(conn, readBufferSize),
        }
    }
	//覆盖net.Conn中的read，使用reader的read这样就增加了缓存
    func (conn *bufferConn) Read(d []byte) (int, error) {
        return conn.reader.Read(d)
    }
```
#### 对封装的灵活应用
- 封装channle来控制流向，确保安全。例如：asyncBuffer，asyncMessage，AsyncWork 
```go
    type t1 struct {
        C <-chan error //只读
    }

    type t2 struct {
        C chan error //正常
    }

    type t3 struct {
        C chan<- error //只写
    }

    func main() {
        c := make(chan error, 1)
        var C1 <-chan error
        var C3 chan<- error
        C1 = c
        C3 = c
        s := <-C1
        println(s)
        //    h := <-C3 //invalid operation: <-C3 (receive from send-only type chan<- error)
        C3 <- errors.New("fdsaf")
    }
```

#### bufferPool内存池
- 里面大量使用atomic方法。
- 还带了统计pool使用情况功能PoolState。（这个习惯值得学习）

# 总结
- 对channel的应用
- 对封装的灵活应用
	- asyncBuffer
