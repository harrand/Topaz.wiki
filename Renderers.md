## Summary
Renderers represent a single render/compute pass. They are comprised of:
- Zero or more [Resources](https://github.com/harrand/Topaz/wiki/Renderer-Resources)
- A set of [shaders](https://harrand.github.io/Topaz/shaders.html)
- Optionally, a [renderer output](https://harrand.github.io/Topaz/classtz_1_1gl_1_1ioutput.html)
- A set of flags, called [renderer options](https://harrand.github.io/Topaz/group__tz__gl2__renderer.html#gac6f74feb8cd57f49c051f5d83a12be5d).

## Creating a Renderer
To create a renderer, you must first access the global [Device](https://github.com/harrand/Topaz/wiki/Device) and then pass a filled-in [`tz::gl::renderer_info`](https://harrand.github.io/Topaz/classtz_1_1gl_1_1renderer__info.html) object to [`tz::gl::device::create_renderer()`](https://harrand.github.io/Topaz/classtz_1_1gl_1_1device.html#a8ac3063b712ef664852318e14830e64d). This method returns a [`tz::gl::renderer_handle`](https://harrand.github.io/Topaz/group__tz__gl2__renderer.html#gac87fead64cd4f4650e0315adb0841297), an opaque handle representing the created renderer.

Note that commonly there is a distinction between a "graphics renderer" and a "compute renderer". Any renderers that were created with a compute shader are considered compute renderers, everything else is a graphics renderer.

You should keep ahold of this handle for the duration of the renderer's lifetime, as you will need it to perform any operations or do any rendering with the renderer.

## Using a Graphics Renderer
Once you have created a graphics renderer, you will have already supplied it with any resources you need, and a shader created previously. If you did not specify a renderer output, the renderer will draw directly to the window images.

To use a graphics renderer, you will need to do add it to the render graph using its handle. To better explain this, see the following example:
```cpp
// Create our renderer.
tz::gl::renderer_info rinfo;
populate_my_renderer_info(&rinfo);
tz::gl::renderer_handle ren = tz::gl::get_device().create_renderer(rinfo);

// Add the renderer to the end of the timeline.
tz::gl::get_device().render_graph = {ren};
```

Everything should look reasonable here, aside from the last line.

### Render Graph
We can proceed no further without understanding what a render graph is. However, this is a complicated topic.

## Using a Compute Renderer
Using a compute renderer is very similar to a graphics renderer. However, some features and operations are not available to compute renderers, aswell as compute renderers having some of its own unique operations.

## Renderer Edits
Edits represent heavy-duty modifications or operations to be carried out on a single renderer. Renderer edits are expensive, but allow you to greatly customise a renderer. Because of this, you should only perform an edit when you need to, and avoid doing it on your common code paths at all costs.

See [here](https://harrand.github.io/Topaz/structtz_1_1gl_1_1renderer__edit.html) for a list of renderer edits.

## Carrying out a Renderer Edit
To perform a renderer edit, you must first [obtain a previously-created renderer object](https://harrand.github.io/Topaz/classtz_1_1gl_1_1device.html#a69c08e8c47168e75301ea9a1e3154a69). It is recommended that you populate an object of type [RendererEditBuilder](https://harrand.github.io/Topaz/classtz_1_1gl_1_1_renderer_edit_builder.html) with your specified edits. When you're ready, you should then invoke [`tz::gl::renderer::edit(RendererEditBuilder)`](https://harrand.github.io/Topaz/classtz_1_1gl_1_1renderer__ogl.html#a191c8012bb11868f5934fd61fbacf168) to carry out the changes.

When carrying out the edit:
* The edits are applied in chronological order. This means that it is valid for example to `buffer_resize` to increase the size of a buffer, and then `resource_write` to write data into it.
* The operation is synchronous, meaning that `edit(...)` returns once all the changes are made.
* If the renderer has GPU work currently in-flight, the call to `edit(...)` will block the current thread until it is complete, before carrying out the specified edits.
* If an edit is considered superfluous (e.g, resizing a buffer to the same size), then it may be discarded. This means that if all the specified edits are superfluous, the entire operation will early-out, not waiting on any in-flight work to be complete.
    * It is invalid to use a renderer edit for any kind of synchronisation.