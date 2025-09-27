# Developer Notes
## CMake

### Version
OpenSCAD requirement is `cmake` version 3.22.1 which allow minimum distro version of

* Ubuntu Jammy Jellyfish (22.04 LTS)
* Debian 11 (Bullseye)

https://cmake.org/cmake/help/v3.22/manual/cmake-commands.7.html

For more details, see [[Build-Matrix]]

### Debugging

Enable debug for the lookup process for packages and libraries
```
-DCMAKE_FIND_DEBUG_MODE=ON
```
It's possible to enable full tracing of the `cmake` execution for specific input files with an extra option to expand variable names to actual values with an additional flag
```
--trace-source=CMakeLists.txt --trace-source=FindOpenCSG.cmake --trace-expand
```

### Use clang

```
CC=clang CXX=clang++ cmake
```

## Valgrind support
Valgrind does not support the rounding math flags required by CGAL, so running normal OpenSCAD builds with `valgrind` is not possible.
In cases where potential CGAL issues are not relevant, it's possible to build with
```
qmake ... DEFINES+=CGAL_DISABLE_ROUNDING_MATH_CHECK
```
which disables the check for rounding math support.

## Enable clang build
Link: [clang leak sanitizer](https://clang.llvm.org/docs/LeakSanitizer.html)

Qmake ships a spec configured for clang, only the additional flags need to be added.
```
qmake -spec linux-clang ... QMAKE_CXXFLAGS="-fsanitize=address" QMAKE_LFLAGS="-fsanitize=address"
```
Optionally add `ASAN_OPTIONS=detect_leaks=1` when running the application.