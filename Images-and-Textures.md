# Summary
It is extremely common for 2D sprites or 3D meshes to have texture-coordinates mapping against a specific texture. Typically, image data is procured CPU-side and is then sent to the GPU in a read-only fashion. This remains the case with Topaz, although Terminal Textures allow dynamic streaming of image data between the CPU and GPU in a bidirectional read+write manner.

# Images
### Description
In Topaz, images are simple structures which store image data for the given format, known as `tz::gl::Image`. Alone, this isn't particularly useful as they are mere collections of image data within RAM. Note that `tz::gl::Image` always allocates for its data and it is not planned to add support for static images in the future due to how error-prone it is (stack-overflow).

### Image Formats
Topaz supports various image formats, but there is no 'default' format; you must always choose one. Pixels can have between one and four components, and each component can be comprised of either one unsigned byte (`std::byte`) or one float (`float`). Note that all pixels within a given image have uniform format; you cannot have an image containing pixels of varying formats.

Any combination of format/component types are available, however Topaz only provides typedefs for a select few pixel formats:
* `tz::gl::PixelRGBA8 == tz::gl::PixelRGBA<std::byte>` => 4 components, each an unsigned byte.
* `tz::gl::PixelRGB8 == tz::gl::PixelRGB<std::byte>` => 3 components, each an unsigned byte.
* `tz::gl::PixelRG8 == tz::gl::PixelRG<std::byte>` => 2 components, each an unsigned byte.
* `tz::gl::PixelDepth == tz::gl::PixelGreyscale<float>` => 1 component, a single-precision floating point value. This is the recommended format for depth-textures.

Each of these represent template parameters for `tz::gl::Image<PixelType>`. An example of this would be `tz::gl::Image<tz::gl::PixelRGBA8>` or a custom format such as `tz::gl::Image<tz::gl::PixelRGBA<float>>`.

# Textures
### Description
Textures represent a region of image data storage available to the GPU with minimal latency. In Topaz, Textures are always non-terminal by default.
### Image Data Retrieval
Procuring image data within a `tz::gl::Image` and then preparing it for rendering via a `tz::gl::Texture` is common. The code snippet below shows an example of this:

```cpp
tz::gl::Image<tz::gl::PixelRGBA8> my_image_data = ...;
tz::gl::Texture my_texture;
my_texture.set_data(my_image_data); // my_texture now contains the given image data which was in a RGBA 1-byte-per-component format.
```

Note: If a given `tz::gl::Texture` already contains image data of some format F, then sending new image data of the same dimensions and with the same format F, then the underlying GPU-friendly data-store is not reallocated. This vastly reduces driver overhead. While this is available to normal texture aswell as terminal textures, the benefit of this is much more clear-cut with terminal textures.

### Non-terminal Textures
Non-terminal textures must always be bound to an existing `tz::gl::ShaderProgram`. To do this, a texture index must be known aswell as a string representing the sampler-name used in the shader source. See the following example:

```cpp
tz::gl::Texture some_tex = ...;
tz::gl::ShaderProgram my_shader_program = ...;

my_shader_program.attach_texture(0, &some_tex, "my_sampler");
```

In this example, the sampler within the source of `my_shader_program` with the name "my_sampler" will represent the image-data stored within `some_tex`.

In addition, a full example of this can be found in the [tz::gl Graphics Demo](https://github.com/Harrand/Topaz/blob/master/demo/gl/graphics_demo.cpp).

### Terminal Textures

A non-terminal texture can be turned into a terminal texture, but turning a terminal texture back into a non-terminal one is impossible. This is done as follows:
```cpp
tz::gl::Texture my_texture = ...; // my_texture is a non-terminal texture.
my_texture.set_data(some_global_image_data); // *essential*: make sure you set the texture image data to your desired format/dimensions like this before making it terminal. once it is terminal, attempting to change these again will assert. in addition, if you don't set anything at all, then trying to give the texture some image data will also assert for the same reason!
// note that if you only know the format/dimensions but dont have any initial image data, you can simply use tz::gl::Texture::resize(tz::gl::TextureDataDescriptor) instead.
my_texture.make_terminal(); // my_texture is now a terminal texture.
// note that my_texture.set_data(...) is valid, but only if the new image data format and dimensions match that currently stored within my_texture.
```

Terminal textures are slightly different from non-terminal textures and may be preferable depending on your use-case. Unlike non-terminal textures, terminal textures cannot be resized, or have their underlying image format changed. However, image data can still be manipulated with another call to `set_data(...)` for both types (for terminal, make sure the new image data has the same format/dimensions as the previous otherwise you will 

Using `tz::render`, devices can be provided a UBO/SSBO containing bindless texture handles if you wish to use textures bindlessly. A minimal example of this can be found below:

```cpp
tz::gl::Texture some_tex = ...; // some_tex is currently a non-terminal texture.
tz::gl::SSBO texture_buffer = ...; // texture_buffer is a non-terminal buffer simply storing a single bindless texture.
some_tex.make_terminal() // some_tex is now a terminal texture.
tz::gl::BindlessTextureHandle tex_handle = some_tex.get_terminal_handle(); // retrieve an opaque handle representing some_tex.
texture_buffer.send(&tex_handle); // send the opaque handle to SSBO data to be used in the shader.

tz::render::Device my_device = ...; // the device we're going to render with.
my_device.add_resource_buffer(&texture_buffer); // tell the device that the SSBO data is needed in the next render invocation.
// do rendering...
```

In addition, a full example of this can be found in the [tz::gl Bindless Texture Demo](https://github.com/Harrand/Topaz/blob/master/demo/gl/bindless_texture_demo.cpp).

### Dynamic Texture Streaming
Terminal textures can be used bindlessly and so avoid state. State is a massive roadblock in the issue of dynamically manipulating image-data CPU/GPU-side without significant headache and overhead. So long as the underlying image data format and dimensions never change, it is feasible to achieve dynamic image data manipulation. See the following example:

```cpp
tz::gl::Image<tz::gl::PixelRGBA8> random_noise() {...} // let's say this function always generates a 1024x1024 image, but the image data itself is randomised and changes every time.

void setup_texture()
{
    tz::gl::Texture noise_tex;
    tz::gl::SSBO& some_buffer = ...; // has enough storage to hold a bindless handle. is used in a render::Device but assume the device is already setup and aware of the SSBO.
    noise_tex.set_data(random_noise()); // initial data set.
    noise_tex.make_terminal(); // noise_tex is now a terminal texture. its dimensions and format must no longer change.
    tz::gl::BindlessTextureHandle noise_handle = noise_tex.get_terminal_handle();
    some_buffer.send(&noise_handle); // send the handle to the SSBO like before.
    // setup the rest of the device properties and proceed to render loop...
}

void render_loop_update_noise(bool regenerate_noise, tz::gl::Texture& noise_tex)
{
    // assume this is invoked every frame. noise_tex is provided from the render setup before.
    if(regenerate_noise)
    {
        noise_tex.set_data(random_noise()); // same dimensions/format as before, but the image data is now different. nothing else needs to be done now; the device/SSBO already know about this textures underlying image data so the change will appear in the next render invocation. no additional headaches.
    }
}
```

If the example is too brief to understand, then a real-world example of this can be found within the [tz::render Terrain Demo](https://github.com/Harrand/Topaz/blob/master/demo/render/terrain_demo.cpp).