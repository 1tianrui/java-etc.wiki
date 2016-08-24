Welcome to the java- wiki!
####Java 源码系列-----反射
反射允许在运行期不知道类名的情况下 检查类，接口，属性，方法。

**通过Class获取类信息**
>class name
>class modifies (public private synchronized ...)
>package info 
>superClass
>implemented interface
>constructors
>methods
>annotation
更多信息参见 javadoc fro java.lang.Class

```
获取Class
Class myO = MyObject.class
Class  myO = Class.forName()
myO.getPackage() //获取包信息
myO.getModifier
myO.getSuperClass
myO.getInterface
myO.getConstructors
...
```


**构造器**

```
//获取指定入参的构造函数
Constructor c = myO.getConstrutor(new Class[]{})

//获取构造函数入参
Class[]paramTypes = c.getParamterTypes()
//通过构造函数实例化
MyO = (MyObject)c.newInstance("args")

```

**Fields**

```
Filed[] fields = myO.getFields()
Field field = aClass.getField("name")
String name = field.getName
Object fieldType = field.getType
//get or set 
field.get(myO)
field.set(myO,value)
```

每个public 的field都对应了一个Field的实例

**Method**

```
Method[] methods = myO.getMethods()
每个public 方法都会对应一个Method实例
Method method = myO.getMethod("name",params)
method.getParameterTypes
method.getReturnType
method.invoke(instance,params) //if instance =null -->static method
```

```
public static boolean isGetter(Method method){
  if(!method.getName().startsWith("get"))      return false;
  if(method.getParameterTypes().length != 0)   return false;  
  if(void.class.equals(method.getReturnType()) return false;
  return true;
}

public static boolean isSetter(Method method){
  if(!method.getName().startsWith("set")) return false;
  if(method.getParameterTypes().length != 1) return false;
  return true;
}
```

**访问私有变量**
Field privateField = MyO.class.getDeclaredField(name)
field.setAccessible(true)

**注解**
注解是在java5添加了一种注释或者描述数据
这些注解可以在预编译期间或者运行时通过java反射处理
[注解解释](http://tutorials.jenkov.com/java/annotations.html)

Annotation[] annotations = aClass.getAnnotations()

**generics**
java泛型会在编译器进行类型擦除，所以在运行时获取不到类型信息，但是这并不完全正确.在一些特定的情形下我们可以获取到泛型的特定信息

**Array**
处理数组反射的trick

**动态代理**
使用java反射可以在运行时创建动态代理, Proxy
用处:
>1.数据库连接
>2.事务管理
>3.mock
>4.aop-like 方法拦截
>...


**动态类的loading & reloading**
 java应用中所有的类都是通过classLoader加载，当一个类加载时它引用的类都会被加载，加载规则是递归的
ClassLoader层级
classloader是层级化组织起来的
如果创建一个新的classloader需要提供一个父级

动态类加载

```
 Class aClass = classLoader.loadClass("com.jenkov.MyClass");
```
动态类重新加载(一般加载时会检测是否已经加载所以重新加载有难度,重新加载只能自己实现classloader)

```
resolve() method will not allow any given ClassLoader instance to link the same class twice
```