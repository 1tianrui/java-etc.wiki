###java ClassLoader

[ClassLoader 沙盒](http://www.securingjava.com/chapter-two/chapter-two-7.html)
类加载器作用:
给定类定义位置，加载类

Class Object Array不是通过类加载器
原始类型不是通过类加载器

类加载器可能被 Sceurity Manager来指向一个安全域

>  JVM三种预定义类型类加载器

我们首先看一下JVM预定义的三种类型类加载器，当一个 JVM 启动的时候，Java 缺省开始使用如下三种类型类装入器：

启动（Bootstrap）类加载器：引导类装入器是用本地代码实现的类装入器，它负责将 <Java_Runtime_Home>/lib 下面的类库加载到内存中。由于引导类加载器涉及到虚拟机本地实现细节，开发者无法直接获取到启动类加载器的引用，所以不允许直接通过引用进行操作。

标准扩展（Extension）类加载器：扩展类加载器是由 Sun 的 ExtClassLoader（sun.misc.Launcher$ExtClassLoader） 实现的。它负责将 < Java_Runtime_Home >/lib/ext 或者由系统变量 java.ext.dir 指定位置中的类库加载到内存中。开发者可以直接使用标准扩展类加载器。

系统（System）类加载器：系统类加载器是由 Sun 的 AppClassLoader（sun.misc.Launcher$AppClassLoader）实现的。它负责将系统类路径（CLASSPATH）中指定的类库加载到内存中。开发者可以直接使用系统类加载器。

***Repository***
类存储处的抽象定义，实例可能被用来从不同的源加载类

>方法

>storeClass

> removeClass 

> findClass

> loadClass  

>  clear()

***SyntheticRepository***


1.通过classPath加载类

      private SyntheticRepository(ClassPath path) {
    _path = path;
  }


2.通过键值对来存储加载的类
```
 private HashMap   _loadedClasses = new HashMap(); 
```
3.通过hashmap来存储已经存在的实例

    private static HashMap _instances = new HashMap(); 


sotreClass方法:
>存储，并setRepository  

    public void storeClass(JavaClass clazz) {
    _loadedClasses.put(clazz.getClassName(), clazz);
    clazz.setRepository(this);
 }


加载一个ClassLoader

    if (loaderTypes.contains(c.getSuperclass())) {  loaderTypes.add(c);
      return true;   } 

强引用
弱引用
软引用
幻像引用

Certificate证书类
每个类有目录的访问权限，通过ProtectionDomin和className 来Check

类加载机制：使用父加载器,委托机制

     protected Class<?> loadClass(String name, boolean resolve)
        throws ClassNotFoundException
    {
        synchronized (getClassLoadingLock(name)) {
            // First, check if the class has already been loaded
            Class c = findLoadedClass(name);
            if (c == null) {
                long t0 = System.nanoTime();
                try {
                    if (parent != null) {
                        c = parent.loadClass(name, false);
                    } else {
                        c = findBootstrapClassOrNull(name);
                    }
                } catch (ClassNotFoundException e) {
                    // ClassNotFoundException thrown if class not found
                    // from the non-null parent class loader
                }

                if (c == null) {
                    // If still not found, then invoke findClass in order
                    // to find the class.
                    long t1 = System.nanoTime();
                    c = findClass(name);

                    // this is the defining class loader; record the stats
                    sun.misc.PerfCounter.getParentDelegationTime().addTime(t1 - t0);
                    sun.misc.PerfCounter.getFindClassTime().addElapsedTimeFrom(t1);
                    sun.misc.PerfCounter.getFindClasses().increment();
                }
            }
            if (resolve) {
                resolveClass(c);
            }
            return c;
        }
    }



ClassLoader加载类有限，又要实现线程同步，避免加载一个类就要锁整个容器，采用每个类产生一个锁

