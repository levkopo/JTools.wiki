> Added in 0.1

These tools help you work with files faster
## Available methods
- [read](https://github.com/levkoposc/JTools/wiki/File-Tools#read-method)
- [addToFile](https://github.com/levkoposc/JTools/wiki/File-Tools#addtofile-method)
- [isExists](https://github.com/levkoposc/JTools/wiki/File-Tools#isexists-method)
- [write](https://github.com/levkoposc/JTools/wiki/File-Tools#write-method)

### Read method
> Added in 0.1

`String read(String path)`

Returns the contents of the file

**Example:**
```
import static com.github.levkoposc.Tools.*;

public class Main{

    public static void main(String[] args) {
        String content = file.read("./file.txt");
        println(content);
    }
}
```
### AddToFile method
> Added in 0.1

`boolean addToFile(String path, String str)`

Adds content to file and returns the result

**Example:**
```
import static com.github.levkoposc.Tools.*;

public class Main{

    public static void main(String[] args) {
        if(!file.addToFile("./file.txt", " world!"))
            println("I can't create file =(");
    }
}
```
### IsExists method
> Added in 0.3

`boolean isExists(String path)`

Checks if a file exists

**Example:**
```
import static com.github.levkoposc.Tools.*;

public class Main{

    public static void main(String[] args) {
        if(!file.isExists("./file.txt"))
            println("File not exists");
        else println("File exists");
    }
}
```
### Write method
> Added in 0.1

`boolean write(String path, String str)`

Writes text to a file and returns the result

**Example:**
```
import static com.github.levkoposc.Tools.*;

public class Main{

    public static void main(String[] args) {
        if(!file.addToFile("./file.txt", " world!"))
            println("I can't create file =(");
    }
}
```