## Creating a new project
This tutorial does not require any specific development environment. For the sake of brevity, we will be using a basic text-editor on Windows with no IDE. However, if you're using an IDE you should still be able to follow along.

For this tutorial we'll call the project 'Tutorial'. Simply create a new project in your IDE, create a directory or clone an empty repository if you want your project to be on GitHub/equivalent.

img goes here

## Obtaining the engine
You should checkout the directory in a subdirectory in your project directory. You don't have to give this any particular name, although you should be consistent. In this tutorial, we will clone Topaz into the 'Tutorial/engine' subdirectory. **Make sure you checkout Topaz recursively!**

img goes here

## Initialising the project
Create a new `CMakeLists.txt` within the top-level 'Tutorial' directory. Name your project, minimum cmake version and then add 'engine' as a subdirectory, so Topaz' cmakelists is included.

img goes here

## Running the Demo
You can skip this step if you already know your machine supports the engine.

Open up a terminal with 'Tutorial' as the working directory. Invoke the following command:
`python engine/configure.py debug vulkan <your CMake Generator here>`
- If you would rather use OpenGL, you can specify 'opengl' instead of 'vulkan'.
- If you don't know which generator to use, you can find a list of [cmake generators here.](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html).

This should create the 'Tutorial/build/vulkan_debug' subdirectory. Change into that directory and then you should be able to run your build command (e.g make, ninja etc...). If you use visual studio, a solution should now exist here which you can use to build the engine instead.

Build and run the target known as `tz_triangle_demo` and then run it. You should see a window open displaying a coloured triangle. If you do, great! If not, you should proceed to troubleshooting (or attempt an OpenGL build instead).