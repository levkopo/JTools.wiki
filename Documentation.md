# Quick start
To quickly start working with the library, import Tools class with static fields
```
import static com.github.levkoposc.Tools.*;
```

# Available Tool Departments
- [Main Tools](https://github.com/levkoposc/JTools/wiki/Documentation#main-tools)
- [File Tools](https://github.com/levkoposc/JTools/wiki/File-Tools)
- [Logs Tools](https://github.com/levkoposc/JTools/wiki/Logs-Tools)
- [Security Tools](https://github.com/levkoposc/JTools/wiki/Security-Tools)
- [Reflection Tools](https://github.com/levkoposc/JTools/wiki/Reflection-Tools)

# Main Tools
> Added in 0.1

Provides basic library functionality

## Available methods
- [print](https://github.com/levkoposc/JTools/wiki/Documentation#print-method)
- [println](https://github.com/levkoposc/JTools/wiki/Documentation#println-method)
- [runOnThread](https://github.com/levkoposc/JTools/wiki/Documentation#runonthread-method)
- [getThread](https://github.com/levkoposc/JTools/wiki/Documentation#getthread-method)
- [atomic](https://github.com/levkoposc/JTools/wiki/Documentation#atomic-method)
- [array/list](https://github.com/levkoposc/JTools/wiki/Documentation#arraylist-method)

### Print method
> Added in 0.1

`void print(Object object)`

Displays text without hyphenation

**Example:**
```
import static com.github.levkoposc.Tools.*;

public class Main{

    public static void main(String[] args) {
        print("Hello World!");
    }
}
```
### Println method
> Added in 0.1

`void println(Object object)`

Displays text with hyphenation

**Example:**
```
import static com.github.levkoposc.Tools.*;

public class Main{

    public static void main(String[] args) {
        println("Hello World!");
    }
}
```
### RunOnThread method
> Added in 0.1

`void runOnThread(String name, Runnable runnable)`

Creates a new topic named

**Example:**
```
import static com.github.levkoposc.Tools.*;

public class Main{

    public static void main(String[] args) {
        runOnThread("name", ()->{
            println("Hi!");
        });
    }
}
```
### GetThread method
> Added in 0.1

`Thread getThread(String name)`

Returns by name thread created by runOnThread method

**Example:**
```
import static com.github.levkoposc.Tools.*;

public class Main{

    public static void main(String[] args) {
       runOnThread("name", ()->{
            //TODO: Thread code
        });

       Thread thread = getThread("name");
    }
}
```
### Atomic method
> Added in 0.3

`T atomic(Supplier<T> supplier)`

Swift implementation of the AtomicReference class

**Example:**
```
import static com.github.levkoposc.Tools.*;

public class Main{

    public static void main(String[] args) {
        Object atomic = atomic(()->{
            Object value = null;
            //TODO: Your atomic operations
            return value;
        });
    }
}
```
### Array/List method
> Added in 0.3

`T[] array(T... array)`
`List<T> list(T... list)`

Create a array or list
**Example:**
```
import static com.github.levkoposc.Tools.*;

public class Main{

    public static void main(String[] args) {
        Object[] array = array(123, "string", 123);
        List<Object> list = list(123, "string", 123);
    }
}
```
