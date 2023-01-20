## Welcome to Topaz
Welcome to a new quick start guide, targeting Topaz 4.0.0 and later. The focus of this guide is to get a basic introduction on how the engine can be used, and may act as a stepping stone for working on your own application.

## Creating a new project
Unlike higher-level engines, you create your project manually, and you have absolute control over how you want to organise it. In this example, we organise the project as follows:
* Top-level project directory is named `TopazGuide`
* CMakeLists.txt and CMakePresets.json will exist in the top-level directory.
    * CMakeLists.txt will of course describe our projects source and build information.
    * CMakePresets.json will be a stub which directly inherits Topaz's default presets.
* Our source will be located in `TopazGuide/src`, for now containing an empty main.cpp.
* We will checkout Topaz as a git submodule in `TopazGuide/engine` using the following command:
    * `git submodule add https://github.com/Harrand/Topaz engine`
    * Topaz contains its own submodules, so be sure to run `git submodule update --init --recursive` afterwards.

```
TopazGuide
│   CMakeLists.txt
|   CMakePresets.json
│
└───src
│       main.cpp
│   
└───engine
```

### CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.23)
project(TopazGuide)
add_subdirectory(engine)

tz_add_executable(
    TARGET topazguide
    SOURCES
        src/main.cpp
)
```

### CMakePresets.json
```json
{
	"version": 4,
	"cmakeMinimumRequired":
	{
		"major": 3,
		"minor": 23,
		"patch": 0
	},
	"configurePresets":
	[
		
	],
	"include": [
		"engine/CMakePresets.json"
	]
}
```
### CMake Configure
Topaz's default presets follow the pattern: "host_${renderapi}_${buildconfig}", where:
* `host` means that we are building our application for the architecture of the machine (i.e we are not cross-compiling)
* `${renderapi}` should be either 'opengl' or 'vulkan'. If you have not already installed the Vulkan SDK, do so before trying to proceed with a vulkan build.
* `${buildconfig}` should be either `debug`, `release` or `profile`.
For our purposes, we will choose to build for OpenGL-Debug. To do this, run the following command in the top-level `TopazGuide` directory:
> `cmake --preset host_opengl_debug`

As I am on windows, this generates a new `build/Windows_opengl_debug` directory. If you are on linux, expect to see a `build/Linux_opengl_debug` directory instead. If you get an error, now's the time to begin troubleshooting.

Open a terminal in the new directory. You should be able to now build the `topazguide` target. Of course, if `main.cpp` is empty you'll get a linker error!
> **_NOTE:_**  The target to just build the engine is `topaz`, and to build & run unit tests, use the `tztest` target. This will be a good way to confirm that the engine is setup and builds correctly.

### main.cpp
```cpp
#include "tz/tz.hpp"

int main()
{
    tz::initialise();
    tz::terminate();
}
```
Build and run `topazguide` again, and you will have successfully ran your first Topaz application. It of course doesn't do anything, and the window closes instantly, but we're well on our way to having something appear on the screen.

## Graphics
In order to draw anything using Topaz, you should be familiar with shaders. If you don't know what a shader is, now's the time to hit pause on this guide and do some learning, as you will struggle from now on.

Let's have our application draw something very basic -- A black triangle on a red background. To do this, we will need to:
* Create a vertex shader. As we're only drawing a single triangle, the vertices can be hard-coded in the shader.
* Create a fragment shader. Once again, we know that we want our triangle to be black, so we can hard-code that too.
* Create a `tz::gl::renderer` using these shaders to draw the triangle every frame, until the user requests to close the window.

Topaz gives you the freedom to handle shaders however you wish -- If you're on an OpenGL build, you could simply pass in a string literal containing GLSL code to the renderer creation. However, if you're on a Vulkan build, this won't work because the renderer will take SPIRV instead.

To avoid this headache, Topaz supports a bespoke compile-time feature called "TZSL Header Imports". We will use this system to create our shaders as actual files in TZSL (Topaz Shading Language, a custom shading language resembling GLSL), and then integrate them with the build system to automatically generate the compiled code. We can then literally `#include` this compiled code at compile-time in our `main.cpp`, and it will generate the corresponding GLSL/SPIRV depending on which render-api you configured for.

In this example, I will create the shaders in the same `src` directory as `main.cpp`, just for simplicity.
### triangle.vertex.tzsl
```glsl
shader(type = vertex);

// Triangle vertex data.
vec2 positions[3] = vec2[]
(
    vec2(0.0, 0.5),
    vec2(0.5, -0.5),
    vec2(-0.5, -0.5)
);

void main()
{
   out::position = vec4(positions[in::vertex_id], 0.0f, 1.0f);
}
```

### triangle.fragment.tzsl
```glsl
shader(type = fragment);

output(id = 0) vec4 output_colour;

void main()
{
    output_colour = vec4(0.0f, 0.0f, 0.0f, 1.0f); // Solid black.
}
```

Our project now looks like this:
```
TopazGuide
│   CMakeLists.txt
|   CMakePresets.json
│
└───src
│       main.cpp
|       triangle.vertex.tzsl
|       triangle.fragment.tzsl
│   
└───engine
```

Let's make a small addition to our `CMakeLists.txt` to integrate these shaders with our application -- Fortunately it's almost completely trivial:

```cmake
# After tz_add_executable
add_shader(
    TARGET topazguide
    SHADERS
        src/triangle.vertex.tzsl
        src/triangle.fragment.tzsl
)
```

Now that we've integrated the shaders with the build system, we can access the compiled shader code from within the program at compile time, and use it to create a renderer.

### main.cpp
```cpp
#include "tz/tz.hpp"
#include "tz/gl/device.hpp" // for `tz::gl::get_device()`
#include "tz/gl/renderer.hpp" // for `tz::gl::renderer_info`
#include "tz/gl/imported_shaders.hpp" // for `ImportedShaderHeader` and `ImportedShaderSource`

// Include the compiled vertex shader.
#include ImportedShaderHeader(triangle, vertex)
// include the compiled fragment shader.
#include ImportedShaderHeader(triangle, fragment)

int main()
{
    tz::initialise();
    tz::gl::renderer_info info;
    // Retrieve the compiled source code, and pass it to the renderer creation struct.
    info.shader().set_shader(tz::gl::shader_stage::vertex, ImportedShaderSource(triangle, vertex));
    info.shader().set_shader(tz::gl::shader_stage::fragment, ImportedShaderSource(triangle, fragment));
    info.state().graphics.clear_colour = tz::vec4{1.0f, 0.0f, 0.0f, 1.0f};
    
    // Create a new renderer and hold onto its associated opaque handle.
    tz::gl::renderer_handle ren = tz::gl::get_device().create_renderer(info);
    // For each frame until the window closes...
    while(!tz::window().is_close_requested())
    {
        tz::begin_frame(); // A new frame has begun.
        tz::gl::get_device().get_renderer(ren).render(1); // `render(x)` where `x` is number of triangles. In this case, we always know its a single triangle.
        tz::end_frame(); // The frame has ended.
    }
    tz::terminate();
}
```

And voila, enjoy your black triangle on your red background.

## Moving on
* Be sure to read the [documentation](https://harrand.github.io/Topaz/). The engine is richly documented.
    * I would pay particular attention to [the documentation on shaders](https://harrand.github.io/Topaz/shaders.html).
* Learn about the existing [Topaz Demos](https://github.com/Harrand/Topaz/wiki/Demos) to see more intricate examples.
* Learn about [tz::gl Resources](https://github.com/Harrand/Topaz/wiki/Resources) to greatly empower your shaders