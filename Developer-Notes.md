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

## Qt logging
https://doc.qt.io/qt-6/qloggingcategory.html
Categories are declared in the source with Q_LOGGING_CATEGORY.
Configure with rules like
```
    <category>[.<type>] = true|false
```

`$QT_LOGGING_CONF` points at a file that looks like
```
    [Rules]
    *.debug=false
    driver.usb.debug=true
```

Or you can set rules in an environment variable:
```
QT_LOGGING_RULES=*.debug=false;driver.usb.debug=true
```

On Windows logging goes to some system journal.   Setting `$QT_FORCE_STDERR_LOGGING=1` makes it go to standard error.

`$QT_LOGGING_DEBUG=1` tells where it is looking for logging config.

The default location for logging configuration on Windows is not helpful:
```
qt.core.logging: Checking "\mxe\usr\x86_64-w64-mingw32.static.posix\qt6\qtlogging.ini" for rules
```