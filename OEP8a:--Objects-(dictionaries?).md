This proposal includes the "objects" feature from [OEP8](https://github.com/openscad/openscad/wiki/OEP8%3A-Objects-%28dictionaries%3F%29%2C-Geometry-as-data%2C-and-Module-References).

Note:  the object() and has_key() functions have already been added to the development snapshot, but are still shown here.

* Objects (dictionaries?  structures?  associative arrays?)

## Credits

Revar Desmera did the original implementation of object().

## Objects (dictionaries?  structures?  associative arrays?)

The idea is to add a data type equivalent to what JavaScript calls objects, Python calls dictionaries, and some other languages call structures or associative arrays.

### Background
Current development-snapshot OpenSCAD has some support for an object data type, in support of the textmetrics, fontmetrics, and import(json) functions:
* An object has any number of member elements, each of which is of any data type, and each of which has a unique name.
* Objects are, like all other OpenSCAD data items, immutable.
* A member element is identified by its name, either in a constant identifier form `obj.name` or in an array-style form `obj[expr]`.  The identifier form allows only identifier-legal characters; the array-style form allows any characters.  The lookup is case-sensitive.
* An object can be traversed using `for`; `for (name=obj)` yields the names of the object's member elements.
* `is_object(expr)` returns true if the expression evaluates to an object.
* `echo()` and `str()` yield a printable representation of an object, but it does not correspond to legal syntax.
* The current snapshot does not include any way for an OpenSCAD program to create an object; objects are created only as return values from the textmetrics, fontmetrics, and import functions.

### Literal syntax
This proposal adds a syntax for creating an object value:
* `{ name1: expr, name2: expr, ... }`

In that form, names must be legal identifiers.  Names can be enclosed in quotes to allow the use of non-identifier characters:
* `{ "name with spaces": expr, "name-with-dashes": expr }`

Names there must still be constants.  A name can be derived from an expression by enclosing it in parentheses:
* `{ (expr): expr, ... }`

### Object comprehension
Object comprehension resembles list comprehension:
* `for (...) (expr): expr`
  * Specifying the name as a constant is legal but mostly useless.
* `if (expr) name: expr`
* `if (expr) name: expr else name: expr`
  * Where `name` can be any of the three forms above.
* `each obj_expr`
  * Adds each of the members from the object value.
  * Roughly equivalent to `for (k=obj_expr) (k): obj_expr[k]`, except that `obj_expr` is evaluated only once.
* `let(name=expr, ...) ...`
  * As for list comprehension, assigns the specified values and then evaluates the entry that follows.

These are currently in the object comprehension syntax but I'm not sure why:
* `each <object-comprehension>`
* `( <object-comprehension-elements> )`

### String form
echo() and str() are modified to return a string form of the object in the syntax above, using identifier form if possible and constant-string form if not.

### object() function
An early proposal included an `object()` function, sort of the object equivalent of `concat()`.  It is not clear whether object comprehensions make it unnecessary.
* `object(name=expr, ...)`
  * Constructs an object with the specified elements.
* `object([[name_expr, val_expr], ...], ...)`
  * Constructs an object with the specified elements.  Note that the names can be expressions, and that the name-value list can be the result of arbitrary list construction.
* `object(o1, o2, ...)`
  * Constructs an object with the elements from the objects passed.

These can be combined arbitrarily.  If a particular name appears more than once, the last definition is used, so
* `object(o, a="new")`
makes a copy of `o` with `a` replaced.

An array-style entry with no value deletes the name from the accumulating object:
* `object(..., [[name_expr], ...], ...)`

thus
* `object(o, [["a"]])`
yields a copy of `o` without `a`.

### has_key() function

`has_key(obj, key)` returns true if `key` is present in `obj`.

## Open questions

### Terminology

What do we call the "data objects" described above, in an application where "object" is often used to describe a geometric shape?
* "object" for both, disambiguated by context, explicitly "data object" and "geometric object" when required
* "object" for data-objects, "shape" for geometric object
* "dictionary" for data-objects, "object" for geometric object
* ... something else?

### object() needed?
Is the `object()` function desirable, given object comprehension?  Is it technically needed?  Even if it is not technically needed, is it a useful alternative way to look at the problem?

### Name of has_key() function
This name leaves me a bit cold.  Maybe contains(), especially if it is polymorphic in some sense?

## Closed(?) questions

### High-level model

This proposal introduces distinct data-objects and geometric-objects.  A previous proposal (see historical notes on [OEP8](https://github.com/openscad/openscad/wiki/OEP8:-Objects-(dictionaries%3F),-Geometry-as-data,-and-Module-References)) had a single syntax and a single data type, containing both a geometric object and named data elements.  Which to use?  Although I started on the "hybrid" side, I came down on the "distinct" side for two reasons:
* Straightforwardly allows an object to contain two peer geometric objects.
* Object comprehension syntax didn't have to co-exist with top-level OpenSCAD syntax.

### Python-style dictionaries vs JavaScript-style objects

In Python, a dictionary literal is `{ name_expr: value_expr, ... }`.  Constant names must (as in any expression) be in quotes.  In JavaScript object literal syntax, the name is always a constant, perhaps in quotes; elements with dynamically created names are created using array-style assignments after the object is initially created.  Because OpenSCAD data values are immutable, that latter mechanism is not available.  The advantage to the Python form is that constructed names are straightforward; the advantage to the JavaScript style is that constant identifier-legal names are visually simple.  I think that constant identifier-legal names are a much more common case than dynamically-created or non-identifier-legal names.

One commenter opined that dictionaries and objects were in some way different from one another, but I was never able to understand the distinction.
* I've been thinking of JavaScript-style objects, where what ties an otherwise dictionary-like construct to OO is that members might be functions, and those functions can use `this` to refer to the containing object.  Perhaps the commenter was thinking of a more C++/Java(/Python?) style, where classes (and therefore the structure of objects) are declared in advance, before creating any instances.

## Futures

* Methods.  Invoking a function or module reference that is contained in an object (or list?) might, similar to JavaScript `this`, set a special variable `$this` that points at the container.
* Varargs.  Have syntax, functions, or special variables that yield a module or function's argument list as an array, an object, or some combination.  (But note that `echo(x=1, x=1)` is legal but cannot be represented as an object.)
* Spread syntax.  Have a syntax that expands an array or object into a list of arguments to a function or module, e.g. `f(*positional_arg_list)` or `m(*named_arg_object)` or `m(*positional_arg_list, *named_arg_object)`.  Or perhaps JavaScript style `...value`.
