## Java类加载机制
从Class文件到内存中的类，按先后顺序需要经历加载、连接和初始化三大步骤

![类加载过程](https://s2.ax1x.com/2019/03/07/kxULFg.png)

### 加载
加载，指查找字节流，并根据字节流来创建类的过程。
- 数组类没有对应的字节流，直接由JVM生成。
- 对于其他类，JVM需要借助**类加载器**来完成查找字节流的过程。
- 字节流最常见的形式来自Java编译器生成的class文件，也可以在程序内部直接生成（动态代理：运行时计算生成）或者来自网络等。

### 链接
链接，指将创建成的类合并到JVM中，使之能够执行的过程。可分为验证、准备和解析三个阶段。
#### 验证
确保被加载的类能够满足JVM的约束条件。
#### 准备
为被加载类的静态资源分配内存。
- 次阶段还没有对静态字段进行具体初始化。
- 除了分配内存外，部分 Java 虚拟机还会在此阶段构造其他跟类层次相关的数据结构，比如用来实现虚方法的动态绑定的方法表。

#### 解析
解析，将字节码中的符号引用解析成为实际引用。
- JVM没有要求在链接过程中完成解析，只是规定了如果字节码使用了符号引用，在执行这些字节码之前需要完成对这些字节码的解析。
- 在class被加载到JVM之前，这个类无法知道其他类及其方法、字段所对应的具体地址，甚至也不知道自己的方发、字段地址。当需要引用这些成员时，Java编译器会生成对应的符号引用。 
- 如果符号引用指向一个未被加载的类，或者未被加载类的字段或方法，那么解析将触发这个类的加载（但不一定发生链接和初始化）。

### 初始化
类加载的最后一步是初始化，为标记为常量值的字段赋值，以及执行<clinit>方法的过程。只有当初始化完成后，类才正式成为可执行状态。
- 初始化静态字段，可以在声明的时候直接赋值，也可以在静态代码块中对其赋值。如果**直接赋值**的**静态字段**被**final修饰**，并且是**基本类型或字符串**时，该字段会被Java编译器标记成常量，其**初始化直接由JVM来完成**。
- 除被标记为静态常量的的直接赋值操作，以及所有静态代码块中的代码，会被Java编译器置于同一方法中，并命名为<clinit>。
- JVM会通过加锁来保证类的<clinit>方法仅被执行一次。 

#### 触发类初始化的条件
1. 虚拟机启动时，初始化用户指定的类
2. 遇到新建目标实例的new指令时，初始化new指令的目标
3. 遇到调用静态方法的指令时，初始化静态方法所在的类
4. 遇到访问静态字段指令是，初始化改静态字段所在的类
5. 子类初始化会出发父类的初始化
6. 直接实现或间接时间接了的类的初始化会出发该接口的初始化
7. 使用反射API对某个类进行反射，初始化这个类
8. 初次调用MethodHandle实例时，初始化该MethodHandle指向的方法所在的类


#### 不会触发相应类的初始化情况(被动引用)
1. 通过子类引用父类的静态字段，不会导致子类初始化。
2. 通过定义数组来引用类，不会出发该类的初始化。(只是定义了一个容器，容器内并没有具体的内容)
3. 常量在编译期会存入调用类的常量池中，本质上没有直接引用定义常量的类，不会触发定义常量所在类的初始化
4. 通过类名获取Class对象，不会触发类的初始化
5. 通过Class.forName加载指定类，如果指定参数initialize为false时，不会触发类初始化，该参数其实就是告诉JVM是否要对该类进行初始化
```
public static Class<?> forName(String className) throws ClassNotFoundException   
public static Class<?> forName(String name, boolean initialize, ClassLoader loader) throws ClassNotFoundException //允许指定是否初始化，并且指定类加载器 ，若ClassLoader为null，则表示使用启动类加载器
```
6. 通过ClassLoader默认的loadClass方法，不会初始化类
```
protected synchronized Class<?> loadClass(String name, boolean resolve)throws ClassNotFoundException //第二个参数表示是否在加载完后进行验证、准备、解析。    
public Class<?> loadClass(String name) throws ClassNotFoundException//loadClass默认情况只是加载类，不会进行加载类后的一些列动作
```
### 类加载器
类的加载需要类加载器来完成。虚拟机设计团队把加载动作放到JVM外部实现，以便让应用程序决定如何获取所需的类。

![类加载器](https://s2.ax1x.com/2019/03/07/kxUbTS.png)

JVM提供了三种类加载器:
- 启动类加载器(Bottstrap ClassLoader):最顶层加载器，有C++实现，没有对应的Java类。负责加载JAVA_HOME/lib目录中或通过-Xbootclasspath指定路径中的被虚拟机认可类。
- 扩展类加载器(Extentsion ClassLoader):负责加载JAVA_HOME/lib/ext目录或通过java.ext.dirs系统变量指定路径中的类库。
- 应用程序加载类(Application ClassLoader):负责加载用户路径(classpath)上的类库

#### 双亲委派
当一个类加载器收到类加载任务是会先交给其父类加载器去完成，最终都会传递到顶层的启动类加载器，当父类无法完成加载任务是才交给子类来完成。  
双亲委派的好处就是不管在哪个加载器加载这个类最终都会先委托给顶层加载器加载，这样保证了最终得到的是同一个类。(如rt.jar中的类java.lang.Object)
```
protected synchronized Class<?> loadClass(String name, boolean resolve)
        throws ClassNotFoundException {
    // First, check if the class has already been loaded
    Class c = findLoadedClass(name);
    if (c == null) {
        try {
            if (parent != null) {
                c = parent.loadClass(name, false);
            } else {
                c = findBootstrapClass0(name);//父类加载器为空表示其父类是启动类加载器，findBootstrapClass0
            }
        } catch (ClassNotFoundException e) {
            // If still not found, then invoke findClass in order
            // to find the class.
            c = findClass(name);
        }
    }
    if (resolve) {//表示是否要再加载后完成类的连接(验证,准备,解析)
        resolveClass(c);
    }
    return c;
}
```