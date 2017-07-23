jvm
### jps
启动参数、jvm参数、pid
### jinfo
环境参数
### jstat\
内存分配、GC分析

### jmap\jhat
dump文件的分析
Heap Histogram分析：多次对比，分析GC root 链，查出内存泄漏原因

### jstack
栈分析
jstack $pid
查看所有存活线程在干嘛
线程状态 runnable  blocked waiting
等待可能是网络IO 、死锁、磁盘IO


### OOM分析
堆外内存导致的溢出错误
外部命令导致系统缓慢：执行shell
缓存缺陷
服务速度不对等，使用消息队列缓冲

### JIT:
及时编译，java运行时是虚拟机执行编译完的字节码，但是效率c和c++ 执行二进制码要慢，后来虚拟机对调用次数多的热点代码进行JIT编译，编译为本地码，提高运行速度，缺点就是会消耗程序正常的时间

虚拟机提供了-client -server 两种模式，前者轻量级，后者重量级，会更多的去编译本地代码，使运行时更快


### java 性能调优思路
jdk 版本调整
jvm 进行优化：内存参数调整   gc log    垃圾收集器选择


