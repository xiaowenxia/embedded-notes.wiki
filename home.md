# 面试要点记录
> 主要涉及到嵌入式软件开发、嵌入式驱动开发、RTOS开发、IOT开发等知识点。
---
### 要点
- [x] c基础知识
- [x] 数据结构（链表 hash表 排序算法 设计模式等）
- [x] 外设（串口 网口 i2s i2c spi sdio等）
- [x] ARM cortex-m0 m3 m4 A8等芯片架构
- [ ] 操作系统（内存管理 进程管理 实时性要求 任务间通讯等）
- [x] tcpip协议栈（tcpip模型 分层结构 ip tcp udp icmp igmp tftp http ftp等协议）
- [x] linux 多线程 多进程通讯 linux系统任务调度和中断
- [ ] bash命令 shell makefile python github go javascript
- [ ] linux 启动过程
---
#目录
* [c语言基础](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础)
    * [c基础](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#c基础)
        * [数据类型说明](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#数据类型说明)
        * [volatile](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#volatile)
        * [指针](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#函数指针)
        * [const](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#const)
        * [main函数的返回值](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#main函数的返回值)
        * [浮点数存储方式](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#浮点数存储方式)
    * [c题目](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#c题目)
        * [printf返回值](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#printf返回值)
        * [enum枚举类型](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#enum枚举类型)
        * [可变参数函数](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#可变参数函数)
    * [链表](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#链表)
    * [排序算法](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#排序算法)
        * [选择排序](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#选择排序)
        * [插入排序](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#插入排序)
        * [希尔排序](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#希尔排序)
        * [冒泡排序](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#冒泡排序)
        * [快速排序](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：c基础#快速排序)
* [linux知识点](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发)
    * [关键命令说明](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#关键命令说明)
        * [系统关机命令](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#系统关机命令)
        * [linux查看文本的指令](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#linux查看文本的指令)
        * [mount](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#mount指令)
        * [dmesg](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#dmesg)
        * [grep](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#grep)
        * [find](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#find)
        * [lsusb](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#lsusb)
        * [lsof](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#lsof)
    * [linux软件开发知识点](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#linux软件开发知识点)
        * [linux进程间通讯方式](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#linux进程间通讯方式)
        * [内存申请函数](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#内存申请函数)
        * [gcc编译过程](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#gcc编译过程)
        * [文件系统](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#文件系统)
        * [硬链接和软连接](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#硬链接和软连接)
        * [linux内核子系统](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#linux内核子系统)
        * [进程几种状态](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#进程几种状态)
        * [文件系统组成](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#文件系统组成)
        * [linux文件类型](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#linux文件类型)
        * [linux常用的系统调用函数](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#linux常用的系统调用函数)
        * [fork函数](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#fork函数)
        * [僵尸进程](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#僵尸进程)
        * [常见文件说明](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#常见文件说明)
        * [proc目录说明](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#proc目录说明)
        * [fopen参数说明](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#fopen参数说明)
    * [linux驱动开发知识点](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#linux驱动开发知识点)
    * [makefile](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#makefile)
    * [shell](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：linux软件开发#shell)
* [freertos 源码详解](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：freertos-RTOS)
    * [协程--croutine.c](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：freertos-RTOS#协程--croutine.c)
* [tcpip协议栈知识点](./tcpip协议栈.md)
    * [tcpip模型](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：tcpip协议栈#tcpip模型)
    * [以太网协议](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：tcpip协议栈#以太网协议)
    * [ARP协议](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：tcpip协议栈#ARP协议)
    * [TCP协议](https://github.com/xiaowenxia/embedded-notes/wiki/嵌入式笔记：tcpip协议栈#TCP协议)
bf1bbae0a0cf9fb501542b3764d1c2ff4f414995