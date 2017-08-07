# 内存划分

![](http://www.mincoder.com/images/201520/387f5jnxmiCLjjsG.png)

## 堆内存
### 堆内存用来存放对象示例，堆内存作为频繁GC的区域，那么堆内存都包含那些区域？
1. 年轻代：存放新创建的对象或者经历一次GC但没有回收的对象，年轻代分为eden和survivor，survivor又分为两块均等的区域from space和to space一般Eden和survivor为4:1，根据sun的官方文档表明98%的对象属于朝生夕死
1. 年老代：多次GC之后还未回收的对象移到年老代

## 方法区
### 方法区又称永久代，意为程序运行后即生不灭，生命周期等于程序生命周期，那么方法区又包含什么呢？
1. 类信息：类名、字段、方法
1. 静态区域：静态变量
1. 运行常量池：int、string等常量
## 栈区
### 栈区又包含虚拟机栈、本地方法栈，两者之间的区别在于，虚拟机栈执行的是java代码而本地方法栈执行的是非java代码，那么栈区主要是用来干什么的呢？
由图上看出来栈区由许多线程组成，实际上栈区是为每个线程划分内存的区域，在Hostpot虚拟机里我们可以使用-Xss来指定每个线程分配内存大小，每个线程都有一个方法Stack用来确保执行的流程，线程在调用每个方法时会创建一个Frame压到栈顶，当方法正常返回或者抛出异常栈帧出栈。Frame即为栈帧，用来存放方法的入参、局部变量、当前方法运行时常量池引用、返回常量值或者对象地址


![](http://www.mincoder.com/images/201520/Um6tRnldYLnhM920.png)

## JVM配置参数
![](http://mmbiz.qpic.cn/mmbiz_png/eZzl4LXykQzE9Sle8OWrW8LlGw4L86EIXQ1UMCkje9NvJMyaiaZ0G5nQsOVZuowhZkyBtp8ws5iba7pYeuaf5cZw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)