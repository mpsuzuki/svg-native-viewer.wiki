## on GNU/Linux: Reduce the external dependencies

Skia is a cross platform huge 2D graphic library. The remarkable difference from Cairo are:
* The Windows port of Cairo uses GDI (via Win32 API), but the Windows port of Skia uses more modern WPF.
* The X11 port of Cairo can work with very legacy X11 protocol, but X11 port of Skia requests GLX interface.
If Skia is built for GNU/Linux, it assumes so many component libraries are assumed to be available as the system component by default configuration. Therefore, if you would build Skia on a GNU/Linux and would use it on different distribution or major releases, the external dependencies should be minimized.

### on GNU/Linux: Disable some basic modules
Because Skia is a graphic library, it does not provide a switch to build as a "headless" library - for example, there is no configurable option to disable GLX interface.
