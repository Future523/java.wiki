# `T`和`Class<T>`
`private T product; `//代表一个类型<br>
`private Class<T> product; `//代表一个类类型<br>
这两个什么区别呢？单独的T代表一个类型 而Class<T>代表这个类型所对应的类<br>


根据类类型即xxx.class可以来反射生成一个实例，而单独用T没法做到。<br>
例<br>
`T jsonString= JSON.parseObject(String text, Class<T> clazz);`<br>
等于<br>
`Person person = JSON.parseObject("{\"name\":\"\future",\"age\":23}", Person.class);`<br>

# `<?>`和`<T>`
参数?和T对于编译器来说<br>
T代表某一固定类型，容器里只能存放一种类型即T为string则List<T>只能存放string，在实例化的时候必须指定类型<br>
?代表通用类型，表示容器类型不固定而不是容器存放类型不固定，该容器是什么类型都可以，但该容器类型固定了只能存放对应类型<br>
示例：<br>
`List<Apple> apples = new ArrayList<>();`<br>
`List<Plant> plants = new ArrayList<>();`<br>
`List<?> objects = plants;`<br>
`objects = apples;`<br>

`List<?> objects = new ArrayList<>();`<br>
`objects.add(new Apple("apple1")); // 编译报错`<br>
`objects.add(new Fruit("fruit1")); // 编译报错`<br>

# `<? super T>`和`<? extend T>`

`<? super T>`<br>   
 一个能放T及T基类的容器，赋值T的派生类容器时会编译出错，但是可以在T的容器里塞入T的派生类对象，然后将T容器赋值给容器`<? super T>`<br>
`<? extend T>`<br>  
 一个能放T及T派生类的容器，赋值T的基类容器时会编译出错，但是可以在T的容器里塞入T的派生类对象，然后将T容器赋值给容器`<? extend T>`<br>

参考代码：Generic
