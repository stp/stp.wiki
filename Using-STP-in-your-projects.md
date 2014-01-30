## As a C/C++ static library

When STP is built it generates a ``lib/libstp.a`` static library which can be used with one of two header files.

- ``include/stp/c_interface.h`` for a C interface to STP
- ``include/stp/cpp_interface.h``for a C++ interface to STP

If you want to use STP in your own project you need to 

- link with the previously mentioned library and the necessary Boost libraries. See [here](https://github.com/stp/stp/blob/master/CMakeLists.txt#L170) for list of Boost libraries we currently use.
- Use one of the interface header files.

There are various ways to do this depending on your building system.

If you use CMake as the build system for your project it is easy to use STP as an external project. An example can be found is the sources in [``examples/simple``](https://github.com/stp/stp/tree/master/examples/simple) that demonstrates this.

## As a C/C++ dynamic library

Right now STP can only be used as a static library. In the future dynamic library support will be added.

## Other language bindings
**TODO**