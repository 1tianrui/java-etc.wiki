http://www.securingjava.com/chapter-two/chapter-two-7.html 
类加载机制被归在java安全的一部分，上述链接讲解非常详细，或者参见java 安全

核心:

###委托机制###

###类加载###: 读class文件，按照java类的定义读入jvm中

(从这里就可以看出类加载怎么设计

下游 : 从哪里读class文件，class文件校验，是否可以载入jvm中，按照什么的数据结构载入jvm

上游 : 如何使用类加载器访问类定义，如何通过类定义创建实例
)'''

###类加载器与命名空间###


###核心方法### : 
loadClass()   
找到合适的类加载器进行类加载操作(委托父层类加载器，如果没有则使用bootstrap类加载器) ,如果没有加载则调用findClass方法

findClass()

向一个字节数组中读入类文件,并创建一个保护域，然后调用defineClass方法

defineClass()

字节码校验，通过字节码构建class对象


