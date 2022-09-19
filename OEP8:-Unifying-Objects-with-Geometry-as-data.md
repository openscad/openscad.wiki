## Object construction and top-level structure:
* `x = { a = 2; b = 3; };`
  * `x.a` == 2
  * `x.b` == 3
* `x = { cube(10); };`
  * Note that this does *not* add a cube to the model.  It constructs an object that represents a cube.  That object might or might not later be added to the model (see below).
  * Geometry will be accessible in only two ways:
    * A declarative statement of the object adds the geometry in the object to the model:
      * `x;` is equivalent to having placed `cube(10);` at that location.
      * `translate([5, 0, 0]) x;` operates as expected, being equivalent in this case to `translate([5, 0, 0]) cube(10);`
    * Data regarding the object's geometry will be accessible with:
      * `data = render(x);`
      * `data = render({ sphere(5); });` would be an inline declaration of an object literal with its data directly accessed.
      * Note that this proposal modifies the proposal of [https://github.com/openscad/openscad/pull/3956 PR#3956], turning the `data = render() cube(10);` syntax into one in which there is now a function named render which receives objects as values, and returns the data describing their geometry.  The returned `data` will be an object containing bounding box information and mesh information such as points and faces (3D) or paths (2D), with the format of this returned object deferred to the linked PR.  The intent of this returned information is that it could be processed during further calculation steps for use of the values, or passed to polyhedron/polygon in identical or modified form.
* `x = { a = 2; cube(10); }`
  * You can access both:
    * `x.a` == 2
    * `x;` places a `cube(10);` at that location in the model.
    * `data = render(x);` obtains the rendered bounding box and mesh data.
* `x = { function f() ... }`
  * To Be Decided (TBD), this either:
    * Is a syntax error.  (This is the simplest default for implementation, and could be optionally modified later if a use-case arises.)
    * Declares a private function f accessible from only within the object literal, but which cannot be accessed as x.f because it is not a reference value in the context.
* `x = { module m() { ... } }`
  * To Be Decided (TBD), this either:
    * Is a syntax error.  (This is the simplest default for implementation, and could be optionally modified later if a use-case arises.)
    * Declares a private module m accessible from only within the object literal, but which cannot be accessed as x.m because it is not a reference value in the context.
* `x = { a = { b=2; cube(10); }; f = function (x) x+5; }`
  * Note that object construction can embed object construction or function references, because they are just expressions.
  * `x.a;` produces a `cube(10);`
  * `x;` produces NO geometry, because it does not contain any.  It only contains an object reference which itself could produce geometry.
  * `x.a.b` == 2
  * `echo(x.f(3));` will echo `8`.
* `function f(x) { size=x+2; cube(size); }`
  * Note that a function can return a constructed object, because it is just an expression.
  * `obj = f(10); obj;` produces a `cube(12);` from the `obj;` statement after the first semicolon, and has `obj.size` == 12.
  * Note that the internally declared `size` was accessible within the object in the call to cube, following existing patterns of local value access within a scope.
  * `f(10);` is a syntax error, or calls another existing module unwisely called `f`, because this was not a function call context.  Note that this is not a permitted method of producing the `cube(12);` because standard OpenSCAD syntax does not permit calling a function in this manner.  This object proposal does not alter this existing behavior.

## Dynamic Construction
* `o1 = { a=2; cube(10); }`
* `o2 = { b=3; sphere(5); }`
* `ocomb = { each o1; each o2; }`
  * `ocomb.a` == 2
  * `ocomb.b` == 3
  * `ocomb;` produces `cube(10); sphere(5);` as if by implicit union.
  * Note that if `o1` and `o2` were to have identical variable names, this would warn as if by redefinition of a variable.  The solution of `ogeometryonly = { o1; o2; }` remains available to combine object geometries without their variables, or `each` can be used on only one to select the variables of only a single component object.
* `o = object(v, …)`
  * Where `v` can be
    * name-value pair:  `name=value`
    * array with one name-value pair:  `[ name, value ]`
    * array with several name-value pairs:  `[ [ name, value ], … ]`
    * Object
  * The result is an object that is the union of all of its arguments.
  * If a member is mentioned more than once, the last one wins.
  * A value of `undef` is allowed.
    * Should it yield a member with a value of `undef`, or should it remove the member? I prefer removing, unless there’s another syntax for that.  That seems more useful and less confusing.
* Not clear exactly how this interacts with geometry
  * If geometry is just a member, then that answers the question; last geometry wins.
* Note that this offers two features over basic {...} object construction:
  * Member names can be calculated strings.
  * Allows creating modified copies of objects.
* Concern:  if the member name is not suitable as an identifier, it is not clear what form `str(obj)` or `echo(obj)` would use.

## Adding such an object to the model:
* Given `x = { ... };`, add it to the model via
  * `render(x);`
* Previous ideas:
  * `import(x);`
  * `import(x.something);`
  * `import(something(x));`
  * `add(...as above...);`
* Note that although I say "to the model", this would really add to the CSG tree currently being constructed... which might itself be part of an object construction.

## Rendering such an object into mesh data
* Given `rx = render(x);`:
  * Maybe represent mesh as colored-polyhedron representation

        [
            {
                color="...";
                // as for polyhedra
                points=[...];
                faces=[...];
            }
        ]

* Note that this allows for returning several individually-colored polyhedra.


## Adding a rendered mesh to the model
* Probably as for adding a CSG tree, no matter which representation is chosen for rendered meshes.

## Comments
* Note that the *only* syntax added is the ability to use { … } as an expression.  The contents of the expression are standard top-level assignment/module-invocation syntax, and once constructed the value is an object value and can be handled like any other object value.
* Maybe x = { cube(10); } directly yields mesh data, without a visible intermediate CSG stage.  Maybe that is a later evolution, when multi-color rendering is supported.  At that point, render(x) would not be necessary.


## Related features
These are mostly orthogonal or additional to the features above, but are sometimes tied together in people’s ideas.
### Module literals (module references)
* `m = module(parameters) {...};`
  * m is a reference to that module, can be invoked like so:
  * `m(arguments);`
* `m = module(parameters) mod(...) mod(...);`
  * Conventional module syntax would say that the braces are not required if there’s only one module chain, but I worry that parsing will be problematic in the expression context.
* *Maybe* it would be possible to introspect m - e.g., to determine the number of arguments that it expects, the names of the arguments, or the default values.  But only maybe.

### Object-oriented function or module call
* `x = { f = function () …; m = module () …; };`
  * `x.f` is a function.
  * `x.m` is a module.
  * `x.f(...)` or `x.m(...)` would pass `$this=x` to `f` or `m`, so that `f` or `m` can refer to the object that it was called on.


** Historical notes
### CSG tree
IMPORTANT:  Following is retained for history only; current thinking is that the CSG tree is opaque and the program cannot inspect it.
* Ignoring how you get to the CSG tree from the created object.
* Note that this is a CSG tree, equivalent to what you see with Design/Display CSG Tree.  It is the result of executing statements.  It is *not* executable in any sense.  You would not see ‘op=xxx‘ referring to a non-built-in module any more than that could appear in Design/Display CSG Tree.
* `{ cube(10); }`
  * Maybe just a single operation

        {
            op="cube";
            args={ size=[10,10,10]; center=false; };
        }

  * or maybe an array that implies union

        [
            {
                op="cube";
                args={ size=[10,10,10]; center=false; };
            }
        ]

  * or maybe explicit union

        {
            op="union";
            children=[
                {
                    op="cube";
                    args={ size=[10,10,10]; center=false; };
                }
            ];
        }

  * or maybe op=”group”.
* `{ cube(10); cube(20); }`
  * Maybe an array that implies union

        [
            { op="cube"; args={ size=[10,10,10]; center=false; }; },
            { op="cube"; args={ size=[20,20,20]; center=false; }; }
        ]

  * or maybe explicit union (or group):

        {
            op="union";
            children=[
                { op="cube"; args={ size=[10,10,10]; center=false; } ;}
                { op="cube"; args={ size=[20,20,20]; center=false; } ;}
            ];
        }

* `{ translate([1,2,3]) cube(10); }`
  * One of the schemes above for representing a single node, and that node is:

        {
            op="translate";
            args={ v=[1,2,3]; };
            children=[
                { op="cube"; args={size=[10,10,10];center=false;};}
            ];
        }
