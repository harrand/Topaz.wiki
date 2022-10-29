## Resources
Resources are blocks of data which can be shared between the game-code and shaders. They are owned by exactly one renderer.

* Resources can be buffers (`tz::gl::BufferResource`) or images (`tz::gl::ImageResource`)
* Although resources are only owned by a single renderer, resources can be used by other renderers as a reference (See `RendererInfo::ref_resource`)
* All resources have an access specifier, some flags and some data.
    * Access specifier is always one of the following:
        * StaticFixed - Data is set initially and can never be changed/resized. Fastest.
        * DynamicFixed - Data is set initially, but can be written to at any time CPU-side. It cannot be resized. Slower to use.
        * DynamicVariable - Data is set initially, but can be written to or resized at any time CPU-side. Slowest to use.
    * Flags specify special use-cases or optional features for the resource. They are normally unique to a buffer/resource.
        * An example would be IndexBuffer, which indicates that the buffer contains only index data. This is so it is not necessary to do manual index pulling. Obviously, this is only for buffer resources.
        * Another example would be ImageFilterLinear, which indicates linear filtering for an image. By default, images use nearest-filtering.