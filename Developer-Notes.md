# Developer Notes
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