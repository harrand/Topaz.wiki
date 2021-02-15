### Setup
* Make sure you have a Topaz checkout available.
* Create a new directory for your project. To store external libraries, create a 'lib' directory in the project root directory and copy your Topaz checkout into there.
![Dragging the Topaz checkout into an external 'lib' directory.](https://i.imgur.com/Z8FK1yq.png)
* Create a CMakeLists.txt within the root directory. Have it invoke `add_subdirectory(lib)` and then create a second CMakeLists.txt within the lib subdirectory. This in-turn should invoke `add_subdirectory(Topaz)`
* After that, create a source-file and use it in your top-level CMakeLists from which to create the final executable.
![Added source file and amended top-level CMakeLists.txt](https://i.imgur.com/sY0FsTK.png)
* Add the typical "Hello World!" boilerplate to your source file, configure CMake as you wish and generate a makefile and build. Run the result!
```cpp
#include <iostream>
int main()
{
    std::cout << "Hello World!";
    return 0;
}
```
![Running the application](https://i.imgur.com/tn63xdo.png)

If you didn't run into any compile/linker errors and CMake didn't hassle you, then huzzah! You have an application.