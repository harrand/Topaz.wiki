## Summary
A device is an interface through which one would perform major graphics operations within Topaz. The following major operations are carried out through a device:
* Creating, destroying or modifying [Renderers](https://github.com/harrand/Topaz/wiki/Renderers).
* Modifying the [render graph and timeline](https://github.com/harrand/Topaz/wiki/Render-Graph).
* Obtaining the underlying [image format of the window](https://harrand.github.io/Topaz/classtz_1_1gl_1_1device.html#af3bb467ad3c470d6f4352b4ff1a63607).

There is a single global [device object](https://harrand.github.io/Topaz/classtz_1_1gl_1_1device.html) that can be retrieved via [`tz::gl::get_device()`](https://harrand.github.io/Topaz/group__tz__gl2.html#gad7664ebf0e7dba60c61f1f711a60863b)