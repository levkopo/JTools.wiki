These tools help you work with files faster
## Available methods
- [read](https://github.com/levkoposc/JTools/wiki/File-Tools#read-method)
- [addToFile](https://github.com/levkoposc/JTools/wiki/File-Tools#addtofile-method)
- [write](https://github.com/levkoposc/JTools/wiki/File-Tools#write-method)

### Read method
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
### Write method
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