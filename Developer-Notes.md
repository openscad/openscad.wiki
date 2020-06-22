# Developer Notes
## Valgrind support
Valgrind does not support the rounding math flags required by CGAL, so running normal OpenSCAD builds with `valgrind` is not possible.
In cases where potential CGAL issues are not relevant, it's possible to build with
```
qmake ... DEFINES+=CGAL_DISABLE_ROUNDING_MATH_CHECK
```
which disables the check for rounding math support.