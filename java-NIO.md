IO

Java IO类型  BIO ,NIO ,AIO (先后顺序)

首先解释 同步/非同步 阻塞/非阻塞

>是否同步是指是否在同一个线程内处理任务

>是否阻塞是指调用是否立即返回

BIO   阻塞IO

NIO   同步非阻塞IO  (设计模式  reactor)

AIO   异步非阻塞IO  (设计模式  proactor)

两种设计模式对比 -->http://www.cnblogs.com/pigerhan/p/3532695.html

NIO 不同于 BIO 的优化点
>1.多路复用(这个概念是通信领域的，分段/分时复用，这里指通过一个线程来监听多个资源的状态事件)

>2.MMAP（内存文件映射) 传统IO 取数据到用户态空间需要两次复制  disk/mem -->核心态空间  -->用户态
         使用内存文件映射后只需要copy 一次

>3.因为复用，所占用的资源不会随着 FD(打开的文件的标识符)增多线性增长

>4.NIO面向块(缓冲区) 而不是面向字节流 ，效率更高

底层依赖 (以linux为例):
jdk 1.7 之前依赖 select & poll
jkd 1.7 以后依赖 epoll

java 实现NIO核心对象
>Channel   通道

>Buffer    缓冲区(读写的介质)

>Selector  监听器(负责监听 注册的 channel&event 组合)

>SelectionKey 复合体(可参见内部属性，做了一个绑定)

eg:
selectionKey = channel.register(selector , event )

int num  = selector.select() //同步 等待通知

Set<SelectionKey> keys = selector.selectionKeys()


>还有两个feature  汇聚和发散