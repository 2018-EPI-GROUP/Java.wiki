#
**自定义异常类**
##
继承Exception类：编译器异常

```java
public void MyException extands Exception{
	/*
	方法内部抛出编译器异常时，必须处理这个异常
	处理这个异常的俩个方法
	1.try-catch
	2.throws抛给调用者
	*/
	public void MyException(){
		super();
	}
	public void MyException(String ErrorMessage){
		super(ErrorMessage);
	}
}
```
#
继承RuntimeException：运行期异常

```java
public void MyException extends RuntimeException{
	/*
	无需处理这个异常，交给Java虚拟机处理
	*/
	public void MyException(){
  		super();
 	}
 	public void MyException(String ErrorMessage){
  		super(ErrorMessage);
 	}
}
```
#
**throws使用**
1.	用于方法定义中，用来指定方法可能抛出的异常**对象**，可以同时抛出多个。
2.	这个异常对象被抛出后，需要由调用方法的人来处理这个异常，也可以继续向上抛出。

```java
public void method() throws MyException{	
	//当这个方法出现异常时，向上抛出一个MyException的异常
}
```
#
**throw使用**

1.	用在方法体中，用来抛出一个异常**对象**。
2.	程序执行到throw语句时立即终止，它后面的语句都不执行。
3.	如果想在上一级处理这个异常，则应该在方法中throws向上抛出
4.	如果想直接捕捉throw抛出的异常，就用try-catch语句。
5.	

```java
public void method1(int m) throws MyException{
	if(m < 0){
		throw new MyException("不能为负数");
	}
}	
```

[来源于CSDN  尉佳浩](https://mp.csdn.net/mdeditor/102869290#)