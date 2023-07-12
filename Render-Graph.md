The render graph is comprised of a timeline, and a set of dependencies.

## Render Graph Timeline
Whenever the device renders the frame, it needs to know which renderers will submit work, and in which order. Whenever you create a renderer, you will have a `tz::gl::renderer_handle` which will be used here.

See the following example:
```cpp
// Create three renderers x, y, and z.
tz::gl::renderer_handle x = tz::gl::get_device().create_renderer(...);
tz::gl::renderer_handle y = tz::gl::get_device().create_renderer(...);
tz::gl::renderer_handle z = tz::gl::get_device().create_renderer(...);

// The timeline shall be comprised of x, and then z.
tz::gl::get_device().render_graph().timeline = {x, z};

// Upon a device render, the GPU work for x will be submitted first, followed by z. Note that as there are no dependencies, the order of execution of `x` and `z` is unspecified. Renderer `y` will not be invoked at all.
tz::gl::get_device().render();
```
In the example above, the timeline is directly assigned. To modify an existing timeline, unfortunately the syntax is slightly uglier. The below example shows us appending `y` to the end of the timeline:
```cpp
auto yval = static_cast<tz::gl::eid_t>(static_cast<tz::hanval>(y));
tz::gl::get_device().render_graph().timeline.push_back(yval);
// Now the timeline is `{x, z, y}`
```

## Dependencies
There are times where a renderer may share a resource with another, or have an output that is also a resource of another renderer. In those cases, one renderer forms a dependency of another. Of course, there are a plethora of ways that a renderer may be dependent on another.

Let's say we are creating a pair of renderers. The first, renderer A, is a compute renderer whose compute shader will write some information into a buffer. The second is renderer B, which is a graphics renderer that draws some triangles. It has a resource referencing the aforementioned buffer belonging to renderer A.

It is essential that renderer A has written what it needs to into the buffer before renderer B goes off to use it to draw geometry. So if renderer A has not finished its work before renderer B begins, we are going to have undefined behaviour.

We can use the render graph to add a dependency as follows:
```cpp
tz::gl::renderer_handle A = tz::gl::get_device().create_renderer(...);
tz::gl::renderer_handle B = tz::gl::get_device().create_renderer(...);
tz::gl::get_device().render_graph().timeline = {A, B};
tz::gl::get_device().render_graph().add_dependencies(B, A); // B depends on A.

// Later on...
tz::gl::get_device().render();
/*
Renderer A instantly submits its GPU work and starts running as soon as possible. When the work is finished, the implementation will signal an internal semaphore.
Renderer B instantly submits its GPU work, but it first waits on that internal semaphore to be signalled.
*/
```
A renderer may depend, or be depended on by any number of other renderers. It is invalid for a renderer to be dependent on itself.

## Render Graph Availability
In [Topaz 4.0](https://github.com/harrand/Topaz/releases/tag/4.0.0) and onwards, the render graph feature is available, which is attached to the global [Device](https://github.com/harrand/Topaz/wiki/Device) via `tz::gl::get_device().render_graph()`.

In [Topaz 3.6.1](https://github.com/harrand/Topaz/releases/tag/3.6.1) or earlier, there is no concept of a render graph, and the only way to synchronise renderers is to use [`tz::gl::renderer_option::render_wait`](https://harrand.github.io/Topaz/group__tz__gl2__renderer.html#gac6f74feb8cd57f49c051f5d83a12be5d). It is also important to note that `tz::gl::device::render()` does not exist in these older versions, instead you are expected to retrieve the underlying renderer objects via `tz::gl::get_device().get_renderer(my_renderer_handle)` and invoke `render()` on that instead.

For these reasons, it is highly recommended to use Topaz 4.0 or later if your render work is not trivial.
