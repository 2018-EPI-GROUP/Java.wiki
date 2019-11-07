代码： 
```
public class Test {

    public static void main(String[] args) {
        System.out.println("return : " + function());
    }

    private static int function() {
        int a = 0;
        try {
            System.out.println("try");
            a = 1;
            return a += 4;
        } catch (Exception e) {
            System.out.println("catch");
        } finally {
            System.out.println("finally");
            System.out.println("a : " + a);
        }
        return a;
    }

}
```
结果：
```
try
finally
a : 5
return : 5
```
**try中没有Exception有return finally中没有return时  
catch不执行  
finally在try中的return执行之后返回之前执行  
在try中返回**
***
代码：
```
public class Test {

    public static void main(String[] args) {
        System.out.println("return : " + function());
    }

    private static int function() {
        int a = 0;
        try {
            System.out.println("try");
            a = 1;
            return a += 4;
        } catch (Exception e) {
            System.out.println("catch");
        } finally {
            System.out.println("finally");
            System.out.println("a : " + a);
            return a += 6;
        }
    }

}
```
结果：
```
try
finally
a : 5
return : 11
```
**try中没有Exception有return  
finally中有return时  
catch不执行  
finally在try中的return执行之后返回之前执行  
在finally中返回**
***
代码：
```
public class Test {

    public static void main(String[] args) {
        System.out.println("return : " + function());
    }

    private static int function() {
        int a = 0;
        try {
            System.out.println("try");
            a = 1;
            return a;
        } catch (Exception e) {
            System.out.println("catch");
        } finally {
            System.out.println("finally");
            a = 3;
        }
        return a;
    }

}
```
结果：
```
try
finally
return : 1
```
**try中没有Exception有return  
finally中没有return时  
返回值（基本类型）不会因finally中的修改而改变**
***
代码：
```
import java.util.HashMap;
import java.util.Map;

public class Test {

    public static void main(String[] args) {
        System.out.println("return : " + function());
    }

    private static Map<String, String> function() {
        Map<String, String> map = new HashMap<String, String>();
        try {
            map.put("block", "try");
            return map;
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            map.put("block", "finally");
            map = null;
        }
        return map;
    }

}
```
结果：
```
return : {block=finally}
```
**try中没有Exception有return finally中没有return时  
返回值（引用类型）会因finally中的修改而改变 但改变的是值而不是地址**
***
代码：
```
public class Test {

    public static void main(String[] args) {
        System.out.println("return : " + function());
    }

    private static int function() {
        int a = 0;
        try {
            System.out.println("try");
            a = 1;
            a = a / 0;
            return a += 4;
        } catch (Exception e) {
            System.out.println("catch");
        } finally {
            System.out.println("finally");
            a = 3;
            return a;
        }
    }

}
```
结果：
```
try
catch
finally
return : 3
```
**try中有Exception有return catch中没有return时  
try中的return不执行**
***
**try中有Exception有return catch中有return时  
catch中return的情况和try中没有Exception有return的情况相同**