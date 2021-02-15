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
    tz::initialise("My First Triangle!", tz::invisible_tag); // invisible window for now.
    {
        std::cout << "Hello World!";
    }
    tz::terminate();
    return 0;
}
```
After making this change, you will be able to use all Topaz features. It is recommended you use braces to introduce an additional scope between initialise and terminate. Various Topaz concepts do essential cleanup upon destruction, and without the extra scope their destruction will take place after `tz::terminate()` which is going to cause significant issues.

We're currently hiding the window because we're not attempting to display it. Let's fix that!
```cpp
#include <iostream>
#include "core/tz.hpp"
int main()
{
    tz::initialise("My First Triangle!"); // this will display a window without the invisible tag.
    {
        tz::IWindow& window = tz::get().window(); // represents a window. this will have "My First Triangle" as its title. you could change this if you wanted. see the documentation for tz::IWindow for more information.
        // let's create an update-loop for the window.
        while(!window.is_close_requested())
        {
            // Rendering operations will go here. Including clearing the window once we have something drawing.
            tz::update(); // Invoke the global update pipeline. This must be done every frame to update any debug-ui and poll for input events.
            window.update(); // Also must be done every frame, or the OS might think the window is inactive and kill it.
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
const float vertices[] = {
	-0.5f, -0.5f, 0.0f, // left  
	0.5f, -0.5f, 0.0f, // right 
	0.0f,  0.5f, 0.0f  // top   
};
// We could do all of the VBO/IBO setup ourselves to match typical OpenGL tutorials, but we'll use the powerful tz::gl::Manager to do the heavy lifting for us. tz::gl::Manager requires fully-packaged meshes, so we'll have to do a bit of boilerplate:
tz::gl::IndexedMesh triangle_mesh;
// the empty braces represent texture coordinates, normals and tangents, none of which we're using.
triangle_mesh.vertices.push_back(tz::gl::Vertex{{vertices[0], vertices[1], vertices[2]}}, {{}}, {{}}, {{}}, {{}});
triangle_mesh.vertices.push_back(tz::gl::Vertex{{vertices[3], vertices[4], vertices[5]}}, {{}}, {{}}, {{}}, {{}});
triangle_mesh.vertices.push_back(tz::gl::Vertex{{vertices[6], vertices[7], vertices[8]}}, {{}}, {{}}, {{}}, {{}});
triangle_mesh.indices = {0, 1, 2};
```

## Uploading Mesh Data and Rendering

Now you can create a `tz::gl::Manager` which will take care of uploading vertex data to the GPU for you (don't forget to #include "gl/manager.hpp"!). After doing all of this work, it will spit out an opaque 'Handle' that you can use to refer to the region of VRAM where the vertex data is stored:
```cpp
tz::gl::Manager man;
tz::gl::Manager::Handle triangle_handle = man.add_mesh(triangle_mesh);
// Managers can hold many meshes at once. If you need to only choose a specific mesh, then the handles are useful. In this case, the manager will only store the one mesh, so you're free to discard the handle here.
```
Now, Managers create their own vertex-array under-the-hood which is where the GPU will find all of the mesh data. We will need to retrieve that vertex-array (known as a `tz::gl::Object`) and bind its state to the GPU so we can render a triangle. This can be done via the unary * operator (essentially dereferencing the Manager). Let's do that and then attempt to draw it.

```cpp
tz::gl::Object* manager_object = *man;

// Update loop!
while(!window.is_close_requested())
{
    // Clear the window's framebuffer before doing anything! #include "gl/frame.hpp"
    window.get_frame()->clear();
    // The tz::gl::Object needs to know in which buffer the indices are stored. Because the Manager did this for us, we will need to ask it:
    std::size_t manager_ibo_id = man.get_indices();
    manager_object.render(manager_ibo_id);
    // Rendering operations will go here. Including clearing the window once we have something drawing.
    tz::update(); // Invoke the global update pipeline. This must be done every frame to update any debug-ui and poll for input events.
    window.update(); // Also must be done every frame, or the OS might think the window is inactive and kill it.
}
```
If you run this, you are likely not to see anything. If you have a particularly old and lenient graphics card, then you may well see a triangle! This is because we're missing a shader.

## Shader Setup

Create a constant within your program to store the following simple shader sources:

Vertex Shader:
```glsl
#version 430
layout(location = 0) in vec3 pos;
void main()
{
    gl_Position = pos;
}
```

Fragment Shader:
```glsl
#version 430
out vec4 frag_colour;
void main()
{
    frag_colour = vec4(1.0, 0.0, 0.0, 1.0); // let's have a solid red triangle.
}
```

Now we will need to construct a Shader Program consisting of this vertex and fragment shader. After that, we will need to bind its state every frame before rendering the `tz::gl::Object`. This will require the includes "gl/shader.hpp" and "gl/shader_compiler.hpp" and the following can be done in the render-setup after the mesh data is setup:

```cpp
// Create the shader program and provide the shader source.
tz::gl::ShaderProgram my_shader;
tz::gl::Shader* vertex = my_shader.emplace(tz::gl::ShaderType::Vertex, my_vertex_shader_source_string);
tz::gl::Shader* fragment = my_shader.emplace(tz::gl::ShaderType::Fragment, my_fragment_shader_source_string);
// Create a shadercompiler which will compile & link the shaders for us.
tz::gl::ShaderCompiler compiler;
compiler.compile(*vertex);
compiler.compile(*fragment);
compiler.link(my_shader);
```
## Finale
Finally, we simply bind the shader within the update loop, then we should see a red triangle.
```cpp
// Update loop!
while(!window.is_close_requested())
{
    // Clear the window's framebuffer before doing anything! #include "gl/frame.hpp"
    window.get_frame()->clear();
    // Bind the shader!
    my_shader.bind();
    // The tz::gl::Object needs to know in which buffer the indices are stored. Because the Manager did this for us, we will need to ask it:
    std::size_t manager_ibo_id = man.get_indices();
    manager_object.render(manager_ibo_id);
    // Rendering operations will go here. Including clearing the window once we have something drawing.
    tz::update(); // Invoke the global update pipeline. This must be done every frame to update any debug-ui and poll for input events.
    window.update(); // Also must be done every frame, or the OS might think the window is inactive and kill it.
}
```

## Notes
You may notice that the triangle is one-sided. This is because Topaz culls back-faces by default, unlike normal OpenGL programs where no culling is performed by default. You can use the debug-ui to enable/disable this if you like, however you can also programmatically disable culling by placing the following code fragment somewhere within the render setup (after `tz::initialise(...)` and its brace but before the update loop):
`tz::get().render_settings().set_culling(tz::RenderSettings::CullTarget::Nothing);`