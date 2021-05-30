## Drawing a triangle with pure tz::gl

Note that the graphics portion of Topaz is comprised of two modules. `tz::gl` is the low-level portion of the module. This tutorial will purely focus on tz::gl and not use any higher-level rendering features at all. This means we'll be knee-deep in the graphics pipeline muck and we're essentially using OpenGL wrappers here. The higher-level `tz::render` module can be used to abstract away much of what's going on here, but that will not be covered for now as it's important to understand what will be going on under-the-hood.

Incase you haven't setup a Topaz application before, see the ["Hello World!" tutorial here.](https://github.com/Harrand/Topaz/wiki/Hello-World-in-a-Topaz-Application)

## Topaz Initialisation

Like many libraries, Topaz must be initialised and terminated and it is your responsibility to do so. Failing to do so properly may assert or simply invoke UB:

```cpp
#include <iostream>
#include "core/tz.hpp"
int main()
{
    constexpr tz::GameInfo info{"My First Triangle", tz::EngineInfo::Version{1, 0, 0}, tz::info()};
    tz::initialise(info); // invisible window for now.
    {
        std::cout << "Hello World!";
    }
    tz::terminate();
    return 0;
}
```
After making this change, you will be able to use all Topaz features. It is recommended you use braces to introduce an additional scope between initialise and terminate. Various Topaz concepts do essential cleanup upon destruction, and without the extra scope their destruction will take place after `tz::terminate()` which is going to cause significant issues.

```cpp
#include <iostream>
#include "core/tz.hpp"
int main()
{
    constexpr tz::GameInfo info{"My First Triangle", tz::EngineInfo::Version{1, 0, 0}, tz::info()};
    tz::initialise(info); // invisible window for now.
    {
        while(!tz::window().is_close_requested())
        {
            tz::window().update();
        }
    }
    tz::terminate();
    return 0;
}
```

## Building a Mesh
Meshes are part of the graphics library (tz::gl), so we will have an additional include and get used to a new namespace. Let's create a very simple indexed triangle mesh before we do the update loop.
```cpp
// make sure you #include "gl/mesh.hpp"
tz::gl::Mesh mesh;
mesh.vertices =
{
    tz::gl::Vertex{{-0.5f, -0.5f, 0.0f}, {1.0f, 0.0f}, {}, {}, {}},
    tz::gl::Vertex{{0.5f, -0.5f, 0.0f}, {0.0f, 0.0f}, {}, {}, {}},
    tz::gl::Vertex{{0.5f, 0.5f, 0.0f}, {0.0f, 1.0f}, {}, {}, {}}
};
mesh.indices =
{
    0, 1, 2
};
```

## Uploading Mesh Data and Rendering

Now you can create a `tz::gl::MeshInput` which can take the mesh created earlier and will be passed to a renderer initialisation soon. `MeshInput` is a derived type of `tz::gl::IRendererInput`, which means that it can be used as an input by a renderer.
```cpp
tz::gl::MeshInput mesh_input{mesh};
```
Now that the input is ready, we need to describe what the render-pass looks like. As the render-pass is going to be trivial, this is very easy:
```cpp
tz::gl::RenderPassBuilder pass_builder;
pass_builder.add_pass(tz::gl::RenderPassAttachment::Colour);
tz::gl::RenderPass render_pass = device.create_render_pass(pass_builder);
```

Now all we need is a shader and then we can build our renderer.

## Shader Setup

Create two shader files in the same directory as your source file.

The vertex shader is simple -- We provided mesh vertex positions in clip-space, so no transformation is needed.
triangle.vertex.glsl:
```glsl
#version 450
#pragma shader_stage(vertex)

layout(location = 0) in vec3 position;
// These are other tz::gl::Vertex attributes. We don't use them but we still need to specify them here.
layout(location = 1) in vec2 texcoord;
layout(location = 2) in vec3 normal;
layout(location = 3) in vec3 tangent;
layout(location = 4) in vec3 bitangent;
void main()
{
    gl_Position = vec4(position, 1.0);
}
```

We're just going to use a solid colour for the sake of simplicity.
triangle.fragment.glsl:
```glsl
#version 450
#extension GL_ARB_separate_shader_objects : enable
#pragma shader_stage(fragment)

layout(location = 0) out vec4 output_colour;

void main()
{
    output_colour = vec4(1.0, 1.0, 1.0, 1.0);
}
```

Now we will need to construct a Shader Program consisting of this vertex and fragment shader. Topaz handles external shader files differently, as Vulkan and OpenGL handle these very differently. The details are irrelevant to you, but the only thing we need to do is inform the engine that it specifically uses these shader files in the CMake flags:

```cmake
# Assume target 'triangle' represents this C++ program.
# Simply add the shaders as dependencies -- The path to the shaders is relative so be careful:
add_shader(
    TARGET triangle
    SHADERS 
        triangle.vertex.glsl
        triangle.fragment.glsl
)
```
Now we can go back to C++ and create the shader program.
```cpp
// Create the shader program and provide the shader source.
tz::gl::ShaderBuilder shader_builder;
shader_builder.set_shader_file(tz::gl::ShaderType::VertexShader, "./triangle.vertex.glsl");
shader_builder.set_shader_file(tz::gl::ShaderType::FragmentShader, "./triangle.fragment.glsl");

tz::gl::Shader shader = device.create_shader(shader_builder);
```
## Renderer
Finally, we can create the renderer!
```cpp
tz::gl::RendererBuilder renderer_builder;
renderer_builder.set_input(mesh_input);
renderer_builder.set_output(tz::window());
renderer_builder.set_render_pass(render_pass);
renderer_builder.set_shader(shader);

tz::gl::Renderer renderer = device.create_renderer(renderer_builder);
```

## Finale
Now that we have everything ready, rendering the triangle every frame is dead-easy:
```cpp
while(!tz::window().is_close_requested())
{
    tz::window().update();
    renderer.render();
}
```

# Full Code
```cpp
#include "core/tz.hpp"
#include "core/vector.hpp"
#include "gl/device.hpp"
#include "gl/render_pass.hpp"
#include "gl/renderer.hpp"
#include "gl/resource.hpp"
#include "gl/mesh.hpp"
#include "gl/shader.hpp"

int main()
{
    constexpr tz::GameInfo info{"My First Triangle", tz::EngineInfo::Version{1, 0, 0}, tz::info()};
    tz::initialise(info);
    {
        tz::gl::DeviceBuilder device_builder;
        tz::gl::Device device{device_builder};

        tz::gl::RenderPassBuilder pass_builder;
        pass_builder.add_pass(tz::gl::RenderPassAttachment::Colour);
        tz::gl::RenderPass render_pass = device.create_render_pass(pass_builder);

        tz::gl::ShaderBuilder shader_builder;
        shader_builder.set_shader_file(tz::gl::ShaderType::VertexShader, "./triangle.vertex.glsl");
        shader_builder.set_shader_file(tz::gl::ShaderType::FragmentShader, "./triangle.fragment.glsl");

        tz::gl::Shader shader = device.create_shader(shader_builder);

        tz::gl::RendererBuilder renderer_builder;
        tz::gl::Mesh mesh;
        mesh.vertices =
        {
            tz::gl::Vertex{{-0.5f, -0.5f, 0.0f}, {1.0f, 0.0f}, {}, {}, {}},
            tz::gl::Vertex{{0.5f, -0.5f, 0.0f}, {0.0f, 0.0f}, {}, {}, {}},
            tz::gl::Vertex{{0.5f, 0.5f, 0.0f}, {0.0f, 1.0f}, {}, {}, {}}
        };
        mesh.indices =
        {
            0, 1, 2
        };
        tz::gl::MeshInput mesh_input{mesh};

        renderer_builder.set_input(mesh_input);
        renderer_builder.set_output(tz::window());
        renderer_builder.set_render_pass(render_pass);
        renderer_builder.set_shader(shader);
        tz::gl::Renderer renderer = device.create_renderer(renderer_builder);
        while(!tz::window().is_close_requested())
        {
            tz::window().update();
            renderer.render();
        }
    }
    tz::terminate();
}
```