## Purpose of Demos

Many modules contain one or more demos. Demos are small, self-contained Topaz programs designed to show-off a specific feature. They are *not* unit-tests. The intended use for demos is for non-automated (manual) acceptance-testing, integration-testing and regression-testing. Unit-tests can only give you so much by themselves.

***

## Relevant Build System Information

Each demo is registered in demo/CMakeLists.txt which each create a new target that is dependent on the current local version of Topaz. When building the project, your build system should accept target names of the following syntax:
`tz_x_demo`
This is the same target name format regardless of the module containing the demo. For example, the basic 'draw a triangle' demo is known as `tz_triangle_demo`.

When building a demo, by default the executable can be found within "build/<vulkan/opengl>_<debug/release>/<module_name>/tz_x_demo". For example, after building 'tz_triangle_demo' on Vulkan-Debug using the default configuration scripts, the result can be found at "Topaz/build/vulkan_debug/demo/gl/tz_triangle_demo".

There is no pseudo-target which depends on all demos, unlike the unit-tests.

***

## Build & Run a Demo
1. Ensure you have a valid checkout of Topaz. Note that Topaz-1 does not have any demos, and your checkout must be from the 15th December 2019 or later.
2. Run the configure python script in the root directory depending on which build config you would like (debug/release). Debug is recommended as you will have more information incase something goes wrong for you. Example: When targetting MinGW Makefiles on Vulkan-Debug, I would navigate to the Topaz root directory and then run `python configure.py debug vulkan "MinGW Makefiles"`.
3. Navigate to the build/vulkan_debug directory and invoke `make tz_x_demo` to build your desired demo. See the list of recommended demos below for inspiration.
4. Assuming it built successfully, run the demo. The expected location of demo executables was explained above.

Example:
1. Done on the 30th May 2021.
2. `cd Topaz && python configure.py debug vulkan "MinGW Makefiles"`
3. `cd build/vulkan_debug && "mingw32-make tz_triangle_demo"`
4. `"demo/gl/tz_triangle_demo"` executes the demo as expected.

## List of Recommended Demos

Topaz Core (tz)
* 'tz_engine_info_demo' | A basic program that prints out the Topaz version used.

Topaz Graphics Library (tz::gl)
* 'tz_triangle_demo' | Displays a static triangle on the screen. A static buffer resource provides an MVP matrix to the shader.
* 'tz_dynamic_triangle_demo' | Similar to tz_triangle_demo, but the triangle moves around. The buffer resource is instead dynamic and its aspect-ratio and position changes every frame.