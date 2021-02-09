# Demos

## Purpose of Demos

Many modules contain one or more demos. Demos are small, self-contained Topaz programs designed to show-off a specific feature. They are *not* unit-tests. The intended use for demos is for non-automated (manual) acceptance-testing, integration-testing and regression-testing. Unit-tests can only give you so much by themselves.

***

## Relevant Build System Information

Each demo is registered in demo/CMakeLists.txt which each create a new target that is dependent on the current local version of Topaz. When building the project, your build system should accept target names of the following syntax:
`topaz_x_demo`
This is the same target name format regardless of the module containing the demo. For example, the demo for terrain in tz::render (Render Terrain Demo) will be called topaz_render_demo.

When building a demo, by default the executable can be found within "build/<debug/release>/<module_name>/topaz_x_demo". For example, after building 'topaz_render_demo' on Debug using the default configuration scripts, the result can be found at "Topaz/build/debug/render/topaz_render_demo". Another example could be 'topaz_window_demo', whose output can be found at "Topaz/build/debug/core/topaz_window_demo".

There is no pseudo-target which depends on all demos, unlike the unit-tests.

***

## Build & Run a Demo
1. Ensure you have a valid checkout of Topaz. Note that Topaz-1 does not have any demos, and your checkout must be from the 15th December 2019 or later.
2. Run the configure python script in the root directory depending on which build config you would like (debug/release). Debug is recommended as you will have more information incase something goes wrong for you. Example: When targetting MinGW Makefiles on Debug, I would navigate to the Topaz root directory and then run `python configure_debug.py MinGW Makefiles`.
3. Navigate to the build/config directory and invoke `make topaz_x_demo` to build your desired demo. See the list of recommended demos below for inspiration.
4. Assuming it built successfully, run the demo. The expected location of demo executables was explained above.

Example:
1. Done on the 9th February 2021.
2. cd Topaz && "python configure_debug.py MinGW Makefiles"
3. cd build/debug && "mingw32-make topaz_terrain_demo"
4. "demo/render/topaz_terrain_demo" executes the demo as expected.

## List of Recommended Demos

Topaz Core (tz)
* 'topaz_window_demo' | Simply opens a new, empty Topaz window. This is the Topaz equivalent to 'Hello World!' If this doesn't run, you have some troubleshooting to do.

Topaz Graphics Library (tz::gl)
* 'topaz_graphics_demo' | Displays a rotating brick with a basic triangle texture. No graphical extensions are utilised in this demo, so this is your bread-and-butter for testing the basic graphics of tz::gl.
* 'topaz_multi_draw_demo' | Displays two red triangle meshes next to each other against a green background. Unlike topaz_graphics_demo, the MultiDraw extension is utilised here. tz::gl makes sparse use of extensions, but MultiDraw is an exception to this rule; it is used so frequently that Topaz outright requires its availability. Attempting to run topaz_multi_draw_demo (and indeed any non-trivial applications) without MultiDraw support is almost certainly going to crash, and I have no intention for supporting older hardware quirks such as this.

Topaz Render Library (tz::render)
* 'lighting_demo' | Displays a large number of textured cubes. The debug-ui (tz::dui) displays a custom window for this demo allowing you to tweak the lighting. The lighting used in the demo is extremely simple blinn-phong shading.
* 'terrain_demo' | Uses cosine-smoothed noise driven by a Knuth random engine to generate a height-map. This is used to tessellate a trivial plane mesh into a much larger terrain mesh used with the height-map to generate pseudo-random terrain without the use of any assets. This is probably the demo that is most visually appealing as other demos are incredibly bare. This is intended as an integration test between tz::algo's noise functionality and tz::render.