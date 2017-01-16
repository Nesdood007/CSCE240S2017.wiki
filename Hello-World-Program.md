#Writing Your First C++ Program
##The Hello World Example

In order to introduce you to programming in C++, we are going to start with a very simple program that prints the words *Hello World* to the Standard Output of the Terminal.

[See Code Here](https://github.com/Nesdood007/CSCE240S2017/tree/master/HelloWorld)

```c++
#include <iostream>

using namespace std;

int main () {
        
    cout << "Hello World" << endl;
        
    return 0;
}
```
## How the code works

**`#include <iostream>`** includes the [C++ IOStream Library](http://www.cplusplus.com/reference/iostream/), which handles printing to and receiving input from the terminal. We need this in order to print "Hello World" to the terminal. Also it is worth mentioning that anything with the *#* symbol before it is telling the compiler to do something.

**`using namespace std;`** imports the functions and public variables from the *std* namespace so that one can type statements like `cout` versus `std::cout` and have it behave the same way. More on that later.

**`int main ()`** is the Main Function header, which returns an int. Some Main function headers also look like `int main(




--> Explain Difference from Java

--> 