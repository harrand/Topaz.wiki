# Summary
Topaz uses an API to interact with your machine's GPU to achieve hardware-accelerated rendering. At present, this API can only be OpenGL. When using the GPU to render, it is unavoidable that application data will need to be accessed from the GPU, such as mesh data, textures and other resources. Having these in RAM is not sufficient, so it must be made available to the GPU.

# Buffers
### Description
Buffers are variable-sized containers for arbitrary data which are available to the GPU in an efficient manner. As there is no restriction on the data stored within a buffer, they are extremely versatile. For this reason, there are many different types of buffers, each specialised for a particular function.

An example of buffer usage would be to procure some mesh data CPU-side, and then store this data within a vertex buffer (`tz::gl::VBO`). After that, a Shader is used so the GPU can access the mesh data and render the mesh efficiently.

### Buffer Types
Topaz supports various buffer types, but there is no 'default' format; you must always choose one. That being said, all buffers share the same core functionality of being a variable-sized container.

### Buffer Data
Let's say we have an array of integers we would like to store within a buffer. Depending on your situation, you might need to only send some data to the buffer once, and never need to touch it again. In this case, sending the data is simple and foolproof:

```cpp
tz::gl::VertexBuffer my_buffer;
// my_buffer.size() == 0 bytes
int my_int_data[8] = {0, 1, 2, 3, 4, 5, 6, 7};
// Resize the buffer so it's large enough to take all of the data.
my_buffer.resize(sizeof(my_int_data));
// my_buffer.size() == sizeof(int) * 8
my_buffer.send(my_int_data);
```

Sending data to the buffer like this is somewhat costly. Resizing a buffer (`tz::gl::IBuffer::resize(std::size_t)`) is very costly, and even more so if you wish to preserve any data existing within the buffer from before (`tz::gl::IBuffer::safe_resize(std::size_t)`). If you wish to manipulate buffer data frequently (perhaps even on a per-object-basis), you might prefer mapped buffers instead. If you wish to manipulate data frequently but the buffer never needs to be resized, you can make the buffer terminal to achieve very efficient data interchange.

Buffers are always non-terminal until you explicitly make them terminal. Once a Buffer is made terminal, it cannot be reverted back to being non-terminal. Making a Buffer terminal is a sacrifice of flexibility for performance; only make the sacrifice if you can afford to do so.

## Buffer Data Mapping
The underlying data of a buffer can be mapped to a CPU-side pointer, which you can manipulate how you wish. Once you're done changing the data, you can unmap this data which will cause the graphics drivers to update the GPU-side memory to match your changes. This is available to both non-terminal and terminal buffers, although terminal buffers offer some advantages.

See the example above, but mapping the buffer instead of sending the data manually:
```cpp
tz::gl::VertexBuffer my_buffer;
// my_buffer.size() == 0 bytes
int my_int_data[8] = {0, 1, 2, 3, 4, 5, 6, 7};
// Resize the buffer so it's large enough to take all of the data.
my_buffer.resize(sizeof(my_int_data));
// my_buffer.size() == sizeof(int) * 8
tz::mem::UniformPool<int> buffer_pool = my_buffer.map_uniform();
for(int i = 0; i < 8; i++)
{
    buffer_pool.set(i, my_int_data[i];
}
buffer_pool.unmap();
```

If your buffer is going to contain data of varying types, chances are it will be easier for you to send it all correctly by mapping the buffer data and manipulating the memory block yourself. The above example uses a UniformPool<int>, which assumes the entire buffer data store consists of ints. Here's another example where that assumption is not made. Let's send the same data, but add a char at the end.
```cpp
tz::gl::VertexBuffer my_buffer;
// my_buffer.size() == 0 bytes
int my_int_data[8] = {0, 1, 2, 3, 4, 5, 6, 7};
// Resize the buffer so it's large enough to take all of the data.
my_buffer.resize(sizeof(my_int_data) + 1);
// my_buffer.size() == (sizeof(int) * 8) + 1
// Retrieve the mapped block CPU-side.
tz::mem::Block buffer_block = my_buffer.map();
// Fill it up using memcpy.
std::memcpy(buffer_block.begin, my_int_data, sizeof(int) * 8);
// Then create a char right at the end.
new (reinterpret_cast<char*>(buffer_block.begin) + 8) char{'g'};
// Finalise changes GPU-side.
my_buffer.unmap();
```

# Terminal Buffers
### Description
Non-terminal buffer data is changed on-demand, and doing so causes some driver overhead to actually make the new data resident GPU-side. Terminal buffers by default are the same, but provide alternative options to send data that approaches zero driver overhead.

When terminal buffers are mapped, the memory block never actually needs to be unmapped before changes are made resident GPU-side. Indeed, you don't have to unmap it at all if you'd prefer. This means that you can store this memory block and make changes whenever you want, which are made resident instantaneously from your perspective. This can be used to achieve dynamic streaming of buffer data without state change. Aside from keeping the GPU-side data store and the CPU-side memory block coherent, no other driver overhead or state changes are involved.

If the example is too brief to understand, then a real-world example of this can be found within the [tz::gl Graphics Demo](https://github.com/Harrand/Topaz/blob/master/demo/gl/graphics_demo.cpp).