### * 首先从TCP断开连接的四次挥手讲起
1. CLient端发送FIN到Server端，表示请求断开连接，同时Client端TCP连接状态置为FIN_WAIT_1
1. Server端收到Client端的FiN后，发送ACK给Client（确认序号为收到序号 + 1），表示收到Client端断开连接请求，同时Server端TCP连接状态置为CLOSE_WAIT
1. Server端发送FiN给Client，表示Server将未发送的数据已发送到Client端，同时Server端TCP连接状态* 1. 4、置为LAST_ACK
1. Client端收到Server端FIN之后，Client进入TIME_WAIT状态，发送ACK给Server端（确认序号为收到序号 + 1），Server端进入CLOSED状态，完成四次挥手

### 问题描述：
* 后台运行一段时间后，执行 netstat -ano|grep -i port|wc -l发现大量连接处于CLOSE_WAIT状态，导致TCP连接数不断上涨，致使无法处理新的客户端请求


### 原因分析：
* TCP连接进入CLOSE_WAIT状态，说明服务端收到客户端的关闭连接请求，却没有发送FIN给客户端，其具体原因是内核将Socket连接置为CLOSE_WAIT状态，应用层却无法感知到一直无法调用Close方法，导致大量连接进入CLOSE_WAIT状态

### 解决办法:
1. 调整linux下/etc/sysctl.conf参数，里面增加

`net.ipv4.tcp_fin_timeout = 30`
`net.ipv4.tcp_keepalive_time = 60`
`net.ipv4.tcp_keepalive_intvl = 30`
`net.ipv4.tcp_keepalive_probes = 5`

 然后执行sysctl -p 让它立即生效
(主要把tcp_keepalive_time 由默认7200秒调小了，当然其他参数也有影响)

1. 修改netty启动TCP参数，

* 去掉ChannelOption.SO_LINGER这个参数，选择ChannelOption.SO_LINGER默认参数 ChannelOption.SO_LINGER-->StandardSocketOptions.SO_LINGER

* 优雅地关闭套接字，或者立刻关闭。当调用closesocket关闭套接字时，SO_LINGER将决定系统如何处理残存在套接字发送队列中的数据。处理方式无非两种：丢弃或者将数据继续发送至对端，优雅关闭连接。事实上，SO_LINGER并不被推荐使用，大多数情况下我们推荐使用默认的关闭方式。SO_LINGER 以秒为单位，最大取值为65535，也就是说，指定时间内残余数据尚未发送完成，那么也立即关闭
简单来说就是应用层调用Close方法后，设置ChannelOption.SO_LINGER后，会在约定时间传送数据，到时间后，Server端发送FIN到客户端，完成四次挥手，关闭连接。