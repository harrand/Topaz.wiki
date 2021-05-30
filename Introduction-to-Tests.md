Note: This is for Topaz-2 and has not yet been updated for Topaz-3. TODO.

## Purpose of Tests

Unit-tests are created to automatically test a single feature of the engine. They are not designed to be useable programs with visual feedback, only returning a result code indicating success/failure.

***

## Relevant Build System Information

Each test is registered in test/CMakeLists.txt which each create a new target that is dependent on the current local version of Topaz. When building the project, your build system should accept target names of the following syntax:
`tz_x_test`
This is the same target name format regardless of the module containing the test. For example, the test for tz::render::Device will be called tz_device_test.

When building a test, by default the executable can be found within "build/<debug/release>/<module_name>/tz_x_test". For example, after building 'tz_device_test' on Debug using the default configuration scripts, the result can be found at "Topaz/build/debug/test/render/tz_device_test".

Unlike demos, there is a pseudo-target which brings in every single unit-test. Building the 'Topaz_All_Tests' target will build & run every single unit test, and succeed if they all succeeded, or fail if at least one test failure occurred. This is particularly useful for continuous integration or doing a quick sanity-check for an engine change.

***

## Build & Run a Test
1. Ensure you have a valid checkout of Topaz. Note that Topaz-1 does not have any tests in this format, and your checkout must be from the 15th December 2019 or later.
2. Run the configure python script in the root directory depending on which build config you would like (debug/release). Debug is recommended as you will have more information incase something goes wrong for you. Example: When targeting MinGW Makefiles on Debug, I would navigate to the Topaz root directory and then run `python configure_debug.py MinGW Makefiles`.
3. Navigate to the build/config directory and invoke `make tz_x_test` to build your desired test. See the list of recommended test below for inspiration.
4. Assuming it built successfully, run the test. The expected location of test executables was explained above.

Example:
1. Done on the 9th February 2021.
2. cd Topaz && "python configure_debug.py MinGW Makefiles"
3. cd build/debug && "mingw32-make tz_device_test"
4. "test/render/tz_device_test" executes the test as expected, which passes.

## Integration Testing
For integration testing, chances are a demo exists which can test the integration of feature X and feature Y for you. If you're creating a new feature to integration-test, it might be worthwhile to create a new demo for it.