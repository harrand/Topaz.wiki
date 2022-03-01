# Drawing a triangle with pure tz::gl

## Topaz Initialisation

Like many libraries, Topaz must be initialised and terminated and it is your responsibility to do so. Failing to do so properly may assert or simply invoke UB:

```cpp
#include <iostream>
#include "core/tz.hpp"
int main()
{
    tz::initialise({.name = "My First Triangle"});
    tz::terminate();
    return 0;
}
```
After making this change, you will be able to use all Topaz features. It is recommended you use braces to introduce an additional scope between initialise and terminate. Various Topaz concepts do essential cleanup upon destruction, and without the extra scope their destruction will take place after `tz::terminate()` which is going to cause significant issues.

```cpp
#include <iostream>
#include "core/tz.hpp"
int main()
{
    tz::initialise({.name = "My First Triangle"});
    {
        while(!tz::window().is_close_requested())
        {
            tz::window().update();
        }
    }
    tz::terminate();
    return 0;
}
```
TODO: Finish

## Learning Resources
* If in doubt, check the [documentation](https://harrand.github.io/Topaz/).
* You can find plenty of demos to learn from [within the demos subdirectory](https://github.com/Harrand/Topaz/tree/master/demo/gl). The 'tz_triangle_demo' is extremely similar to this example program.