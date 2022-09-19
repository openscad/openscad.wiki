## Object construction and top-level structure:
* `x = { a = 2; b = 3; };`
  * `x.a` == 2
  * `x.b` == 3
* `x = { cube(10); };`
  * Note that this does *not* add a cube to the model.  It constructs an object that represents a cube.  That object might or might not later be added to the model (see below).
  * Perhaps the geometry is in a reserved member:
    * `x.something` == CSG tree
    * Maybe something is “geometry”, or “\_geometry”, or just “\_”.
  * or perhaps the geometry is hidden and can be extracted with a function:
    * `something(x)` == CSG tree
  * But:  if it’s hidden, you can’t construct one manually.
  * Tentative thinking is that the geometry is opaque.  Whether it is separately accessible (via x.something or something(x)), and then the result is opaque, is not clear.
* `x = { a = 2; cube(10); }`
  * You can do both:
    * `x.a` == 2
    * `x.something` or `something(x)` == CSG tree
* `x = { function f() ... }`
  * not clear, maybe `x.f` is a function, or maybe nothing since it is neither an assignment nor geometry.  The object construction itself *would* be able to use `f`, but nothing about `f` per se would be returned.
* `x = { module m() { ... } }`
  * not clear, maybe `x.m` is in some sense a module, or again maybe nothing since it is neither an assignment nor geometry.  The object construction itself *would* be able to use `m`, but nothing about `m` per se would be returned.
* `x = { a = { ... }; f = function () ...; }`
  * Note that object construction can embed object construction or function references, because they are just expressions.
* `function f() { ... }`
  * Note that a function can return a constructed object, because it is just an expression.

## Dynamic Construction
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
