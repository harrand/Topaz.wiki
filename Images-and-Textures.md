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

### Shader Interaction

### Bindless Textures

Using `tz::render`, devices can be provided a UBO/SSBO containing bindless texture handles if you wish to use textures bindlessly. An example of this can be found in the [tz::gl Bindless Texture Demo](https://github.com/Harrand/Topaz/blob/master/demo/gl/bindless_texture_demo.cpp)