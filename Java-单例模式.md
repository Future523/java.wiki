### 懒汉模式
* 优点：只在需要的时候采取创建，懒加载
* 缺点：不是线程安全的

### 饿汉模式
* 优点：类加载的时候就去创建，属于线程安全的
* 缺点：不适用于加载配置文件实例化的对象，不适用于开销大的对象

### 线程安全的懒汉模式
双检索机制:<br>
`public class Singleto{ ` <br>
     `private static volatile Singleton singleton= null;`<br>
     `private Singleton(){}`<br>
     `public static Singleton getSingleton(){`<br>
          `if(singleton== null){               // single check`<br>
               `synchronized (Singleton.class){`<br>
                   `if(singleton== null){      // double check`<br>
                        `singleton = new Singleton();  `<br>
                   `}`<br>
               `}`<br>
          `}`<br>
          `return singleton;`<br>
     `}`<br>
`}`<br>
为什么在同步块还要再去判断检查？<br>
如果两个线程同时进入同步代码块之外，A执行完同步代码块 singleton已经实例化，B再去执行同步代码块如果不判断是否为空则又会实例化singleton对象<br>
为什么要用 volatile修饰 singleton？ <br>
这段代码看起来很完美，很可惜，它是有问题。主要在于instance = new Singleton()这句，这并非是一个原子操作，事实上在 JVM 中这句话大概做了下面 3 件事情。<br>
1. 给 instance 分配内存
1. 调用 Singleton 的构造函数来初始化成员变量
1. 将instance对象指向分配的内存空间（执行完这步 instance 就为非 null 了）

但是在 JVM 的即时编译器中存在指令重排序的优化。也就是说上面的第二步和第三步的顺序是不能保证的，最终的执行顺序可能是 1-2-3 也可能是 1-3-2。如果是后者，则在 3 执行完毕、2 未执行之前，被线程二抢占了，这时 instance 已经是非 null 了（但却没有初始化），所以线程二会直接返回 instance，然后使用，然后顺理成章地报错。<br>

有些人认为使用 volatile 的原因是可见性，也就是可以保证线程在本地不会存有 instance 的副本，每次都是去主内存中读取。但其实是不对的。使用 volatile 的主要原因是其另一个特性：禁止指令重排序优化。也就是说，在 volatile 变量的赋值操作后面会有一个内存屏障（生成的汇编代码上），读操作不会被重排序到内存屏障之前。比如上面的例子，取操作必须在执行完 1-2-3 之后或者 1-3-2 之后，不存在执行到 1-3 然后取到值的情况。从「先行发生原则」的角度理解的话，就是对于一个 volatile 变量的写操作都先行发生于后面对这个变量的读操作（这里的“后面”是时间上的先后顺序）。<br>

但是特别注意在 Java 5 以前的版本使用了 volatile 的双检锁还是有问题的。其原因是 Java 5 以前的 JMM （Java 内存模型）是存在缺陷的，即时将变量声明成 volatile 也不能完全避免重排序，主要是 volatile 变量前后的代码仍然存在重排序问题。这个 volatile 屏蔽重排序的问题在 Java 5 中才得以修复，所以在这之后才可以放心使用 volatile。<br>

相信你不会喜欢这种复杂又隐含问题的方式，当然我们有更好的实现线程安全的单例模式的办法。<br>

### 静态内部类 static nested class
我比较倾向于使用静态内部类的方法，这种方法也是《Effective Java》上所推荐的。<br>
`public class Singleton {  ` <br>
    `private static class SingletonHolder {  `<br>
        `private static final Singleton INSTANCE = new Singleton();  `<br>
    `}  `<br>
    `private Singleton (){}  `<br>
    `public static final Singleton getInstance() {  `<br>
        `return SingletonHolder.INSTANCE; `<br>
    `}  `<br>
`}`<br>
这种写法仍然使用JVM本身机制保证了线程安全问题；由于 SingletonHolder 是私有的，除了 getInstance() 之外没有办法访问它，因此它是懒汉式的；同时读取实例的时候不会进行同步，没有性能缺陷；也不依赖 JDK 版本。<br>
