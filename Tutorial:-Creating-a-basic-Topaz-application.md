## Creating a new project
This tutorial does not require any specific development environment. For the sake of brevity, we will be using a basic text-editor on Windows with no IDE. However, if you're using an IDE you should still be able to follow along.

For this tutorial we'll call the project 'Tutorial'. Simply create a new project in your IDE, create a directory or clone an empty repository if you want your project to be on GitHub/equivalent.

![ghwiki](https://user-images.githubusercontent.com/15001925/168499705-2011d8a5-da0f-4001-a94a-d651668ab059.png)

## Obtaining the engine
You should checkout the directory in a subdirectory in your project directory. You don't have to give this any particular name, although you should be consistent. In this tutorial, we will clone Topaz into the 'Tutorial/engine' subdirectory. **Make sure you checkout Topaz recursively!**

![ghwiki](https://user-images.githubusercontent.com/15001925/168499738-cd63f9b8-3135-4de4-88da-491a3300a53a.png)

## Initialising the project
Create a new `CMakeLists.txt` within the top-level 'Tutorial' directory. Name your project, minimum cmake version and then add 'engine' as a subdirectory, so Topaz' cmakelists is included.

![ghwiki](https://user-images.githubusercontent.com/15001925/168499763-0914b51a-80a7-48c0-9d6a-e0cc36a0918f.png)

## Running the Demo (Optional)
You can skip this step if you already know your machine supports the engine.

Open up a terminal with 'Tutorial' as the working directory. Invoke the following command:
`python engine/configure.py debug vulkan <your CMake Generator here>`
- If you would rather use OpenGL, you can specify 'opengl' instead of 'vulkan'.
- If you don't know which generator to use, you can find a list of [cmake generators here.](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html).

This should create the 'Tutorial/build/vulkan_debug' subdirectory. Change into that directory and then you should be able to run your build command (e.g make, ninja etc...). If you use visual studio, a solution should now exist here which you can use to build the engine instead.

Build and run the target known as `tz_triangle_demo` and then run it. You should see a window open displaying a coloured triangle. If you do, great! If not, you should proceed to troubleshooting (or attempt an OpenGL build instead). It should look something like this:

![ghwiki](https://user-images.githubusercontent.com/15001925/168499790-280f7df3-656a-498e-9065-40296f9e9ebe.png)

## Creating the game application
Create a `main.cpp` file in the top-level Tutorial directory. It can be a simple hello-world application, no magic yet. Once you're done, open up the top-level cmakelists once again and let's create the game target. Add the following call:
```cmake
add_app(
	TARGET Tutorial
	SOURCE_FILES
		main.cpp
)
```
Build and run your new `Tutorial` target and ensure it works.

## Topaz Initialisation
Let's make our source file open a window now. To do this, we simply initialise the engine with the `tz::initialise()` function. We will also need to invoke `tz::terminate()` to destroy everything cleanly before we exit. These functions are found within the `core/tz.hpp` header:

main.cpp
========
```cpp
#include "tz/core/tz.hpp"

int main()
{
	tz::initialise();
	tz::terminate();
	return 0;
}

```
If you build and run that, still not much will happen. What we're doing here is initialising the engine with default values, which spawns a window. Because our application doesn't do anything, the program instantly ends and kills the window. Let's make it so that the program doesn't end until the window is closed. To do this, place the following code fragment between `initialise` and `terminate`:
```cpp
	while(!tz::window().is_close_requested())
	{
		tz::window().update();
	}

```
Now if you build and run, you should see a window with some sensible default parameters spawn, and stay open until you close it.

## Drawing a triangle
To draw anything, a `tz::gl::Renderer` is required. Each renderer must also have some form of shader. This is usually a bit of a headache, but Topaz makes this pretty easy with some dark magic.

Let's say our goal is to create a renderer that draws a black triangle on a bright-red background. The triangle won't move, so we can hard-code its positions within the shader.

Topaz has its own shader language and shader compiler, called tzsl. It is similar to GLSL, albeit with plenty of topaz-specific syntax. In the same directory as the main source file, let's create a vertex and fragment shader. It doesn't matter what the filenames are, but it is recommended to use some topaz-centric defaults:

triangle.vertex.tzsl
====================
```glsl
shader(type = vertex);

vec2 positions[3] = vec2[]
(
    vec2(0.0, 0.5),
    vec2(0.5, -0.5),
    vec2(-0.5, -0.5)
);

void main()
{
    out::position = vec4(positions[in::vertex_id], 0.0, 1.0);

}
```

triangle.fragment.tzsl
======================
```glsl
shader(type = fragment);

output(id = 0) vec4 frag_colour;

void main()
{
    // Every pixel of the triangle will be solid black.
    frag_colour = vec4(0.0, 0.0, 0.0, 1.0);
}
```

Now that we've created our shader files, things are going to get a little bit magic, so bear with me. These shaders need to be compiled before the engine can use it, and then the compiled data needs to be given to the renderer somehow. Using some cmake-specific magic, we can do all of this automatically at compile-time. Let's amend our `add_app` call in our cmakelists from earlier:
```cmake
add_app(
	TARGET Tutorial
	SOURCE_FILES
		main.cpp
	SHADER_SOURCES
		triangle.vertex.tzsl
		triangle.fragment.tzsl
)
```

This will register our shader files as actual cmake-targets, which our `Tutorial` target now depends on. When we do this, we get access to some bespoke topaz macros which allow us to retrieve the compiled shader binary data within c++ at compile-time.

We can "include" the compiled vertex shader binary within c++ as follows:
`#include ImportedShaderHeader(triangle, vertex)`
And do the same for the fragment shader. This macro is found in `gl/imported_shaders.hpp`, so you will need to include that first.

Before we go further, double-check that the application still builds and runs! You should notice the executable size increase slightly, but no other behavioural change should be present because we're not using the shader yet.

Let's finally create the renderer. Firstly we will need to include the `tz/gl/renderer.hpp` header. We will create the renderer after initialising topaz, but before we enter the while-loop:
```cpp
// Extra scope because destructors must invoke before we terminate.
{
	tz::gl::RendererInfo info;
	info.shader().set_shader(tz::gl::ShaderStage::Vertex, ImportedShaderSource(triangle, vertex));
	info.shader().set_shader(tz::gl::ShaderStage::Fragment, ImportedShaderSource(triangle, fragment));
	// Don't forget to set the clear (background) colour! The triangle is black so if you don't do this it will be invisible against the black background!
	info.set_clear_colour({1.0f, 0.0f, 0.0f, 1.0f});
}
```

We're almost there! Now we've described what our renderer will do, we should actually create it and then do the rendering every frame. We will need a `tz::gl::Device` to create the renderer. It is used to manage renderers and make sure they cope with changes in conditions (such as if the window is resized). You cannot create a renderer without a device, but devices do not require anything special to construct:

```cpp
tz::gl::Device device;
tz::gl::Renderer renderer = device.create_renderer(info);
```

Finally, let's render one triangle every frame. Place this code-fragment inside the while-loop after the window update:
`renderer.render(1);`

Build and run one more time, and you should see a glorious black triangle staring back at you.

![ghwiki](https://user-images.githubusercontent.com/15001925/168499808-3ccd4610-3532-4a85-b0d6-26abe5943cbc.png)

# Final Code
main.cpp
========
```cpp
#include "tz/core/tz.hpp"
#include "tz/gl/imported_shaders.hpp"
#include "tz/gl/device.hpp"
#include "tz/gl/renderer.hpp"

#include ImportedShaderHeader(triangle, vertex)
#include ImportedShaderHeader(triangle, fragment)

int main()
{
	tz::initialise();
	{
		tz::gl::RendererInfo info;
		info.shader().set_shader(tz::gl::ShaderStage::Vertex, ImportedShaderSource(triangle, vertex));
		info.shader().set_shader(tz::gl::ShaderStage::Fragment, ImportedShaderSource(triangle, fragment));
		info.set_clear_colour({1.0f, 0.0f, 0.0f, 1.0f});

		tz::gl::Device device;
		tz::gl::Renderer renderer = device.create_renderer(info);
		while(!tz::window().is_close_requested())
		{
			tz::window().update();
			renderer.render(1);
		}
	}
	tz::terminate();
	return 0;
}

```

As a final note, remember that the renderer API is renderer-agnostic, meaning you can easily create an opengl configuration and run the tutorial on OpenGL aswell. Simply follow this tutorial again, but replacing 'vulkan' with 'opengl'.

It is completely upto you whether you want to target vulkan or opengl. The idea is that you can build/run your application for either config at any time, entirely free of headaches. If your game does not function identically across both renderers, then you have either discovered a bug in your code or an issue with the engine! If you confirm it's the latter, do raise an issue!