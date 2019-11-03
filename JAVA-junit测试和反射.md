# junit使用：白盒测试  
步骤：    
1定义一个测试类（测试用例）  
建议：测试类名：  
被测试的类名+Test  
包名：xxx.xxx.xx.text  
2定义测试方法：可以独立运行  
建议：方法名：test+测试的方法名  
返回值：void  
参数列表：空参  
3给方法前加@Test  
4导入junit的依赖环境   
  
断言--我断言这个结果是xxx  
断言类：Assert.方法（期望的结果，运算的结果（result））

@Before：  
初始化方法，用于资源申请，所有测试类在执行之前都会先执行该方法  
@After：  
释放资源方法，在所有测试方法执行完后，都会自动执行该方法


反射：框架设计的灵魂  
框架：半成品软件。可以在框架的基础上进行软件开发，简化编码  
概念：将类的各个组成部分封装为其他对像，这就是反射机制

Java在计算机中经历的三个阶段  
First（源代码阶段）  
1创建一个java文件，类.java  
2编译--javac，形成字节码文件 类.class  
三部分重要东西：成员变量，构造方法，成员方法（在硬盘中储存）  
Second（Class类对象阶段）  
3把字节码加载进内存-----通过类加载器（ClassLoader类）  
把 类.class加载进内存  
Class类：用来描述所有字节码的共同特征特征和行为  
成员变量封装为：Filed[]  
构造方法封装为：Constructor[]  
成员方法封装为：Method[]

   Third（运行时阶段）

   反射好处：
   1在程序运行过程中，操作这些对象
   2可以解耦，降低程序的耦合性，提高程序的可扩展性

   获取Class对象的三种方式  
1 Class.forName("全类名")：将字节码文件加载进内存，返回Class对象
     多用于配置文件，将类名定义在配置文件中，读取文件，加载类  
2 通过类名的属性class
     多用于参数的传递  
3 通过对象的方法:对象.getClass()---该方法在Object类中
     多用于对象获取字节码

   使用Class对象：  
获取功能    

      1获取成员变量们  
         Field getField(String name)
         Field[] getFields():获取所有public修饰的变量

         Field getDeclaredField(String name)
         Field[] getDeclaredFields()

       2获取构造方法们
       Constructor<T> getConstructor(类<?>... parameterTypes)
       Constructor<?>[] getConstructors()

       Constructor<T> getDeclaredConstructor(类<?>... parameterTypes)
       Constructor<?>[] getDeclaredConstructors()

       3获取成员方法们
       Method getMethod(String name, 类<?>... parameterTypes)
       Method[] getMethods()

       Method getDeclaredMethod(String name, 类<?>... parameterTypes)
       Method[] getDeclaredMethods()

       4获取类名
       String getName()


       成员变量：Field
         操作：
         1设置值：set（Object obj,Object value）
         2获取值：Object get（Object obj）
         3忽略访问权限修饰符的安全检查：ddd.setAccessible(true);----->暴力反射

         构造方法：Construtor-->作用：创建对象
           创建对象:
              方法一：构造对象.newInstance(......)
              方法二：如果使用空参构造方法创建对象，可使用Class对象的newInstance-->字节码对象.newInstance()

           成员方法：Method-->作用：执行方法
              执行方法：方法对象.invoke(类对象，参数);
              获取方法名称：getName

在反射面前，没有隐私！！！！！！！！都可以通过暴力反射来整活！！！！！！！！！！
