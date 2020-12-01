> Added in 0.2

Tools for working with the Java Reflection API

## Available methods
- [getStaticFieldsByType](https://github.com/levkoposc/JTools/wiki/Reflection-Tools#getstaticfieldsbytype-method)

##### Additional methods for working with DataAnnotation
- [getDataFromMethod](https://github.com/levkoposc/JTools/wiki/Reflection-Tools#getdatafrommethod-method)
- [getDataFromField](https://github.com/levkoposc/JTools/wiki/Reflection-Tools#getdatafromfield-method)
- [getDataFromClass](https://github.com/levkoposc/JTools/wiki/Reflection-Tools#getdatafromclass-method)

### GetStaticFieldsByType method
> Added in 0.2

`Map<String, T> getStaticFieldsByType(Class<T> clazzOf, Class<?> clazz)`

Returns static fields in class by type "T"

**Example:**
```
import static com.github.levkoposc.Tools.*;

public class Main{

    public static String data1 = "1";
    public static String data2 = "2";
    public static String data3 = "3";
    public static String data4 = "4";
    
    public static void main(String[] args) {
        Map<String, String> data = reflection.getStaticFieldsByType(String.class, Main.class);
        println(data)
    }
}
```

### GetDataFromMethod method
> Added in 0.2

`Object[] getDataFromMethod(Class<?> clazz, String name)`

Returns classes as data from DataAnnotation in method

**Example:**
```
import static com.github.levkoposc.Tools.*;

public class Main{

    public static void main(String[] args) {
        Object[] data = reflection.getDataFromMethod(Main.class, "method");
        println(data);
    }
    
    @DataAnnotation({/*TODO: data*/})
    public static void method(){
        //Todo code
    }
}
```
### GetDataFromField method
> Added in 0.2

`Object[] getDataFromField(Class<?> clazz, String name)`

Returns classes as data from DataAnnotation in field

**Example:**
```
import static com.github.levkoposc.Tools.*;

public class Main{

    @DataAnnotation({/*TODO: Data*/})
    public static String dataField = "";

    public static void main(String[] args) {
        Object[] data = reflection.getDataFromField(Main.class, "dataField");
        println(data);
    }
}
```
### GetDataFromClass method
> Added in 0.2

`Object[] getDataFromClass(Class<?> clazz)`

Returns classes as data from DataAnnotation in field

**Example:**
```
import static com.github.levkoposc.Tools.*;

@DataAnnotation({/*TODO: Data*/})
public class Main{

    public static void main(String[] args) {
        Object[] data = reflection.getDataFromClass(Main.class);
        println(data);
    }
}
```