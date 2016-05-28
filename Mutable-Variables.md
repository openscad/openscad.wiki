# Mutable Variables in OpenSCAD

A number of people have requested that we add mutable variables to OpenSCAD, so that traditional imperative programming idioms can be used. There is certainly a demand for this feature, and based on forum discussions, it would make the language easier to use for people who are trying to port standard geometric algorithms into OpenSCAD.

However, the core team who lead OpenSCAD development have expressed a strong desire to preserve the pure, declarative semantics of OpenSCAD. It's for two reasons: to make the language simple and easy to understand for users (who might be designers, not programmers), and so that the implementation can take advantage of referential transparency.

It is possible to introduce imperative features into OpenSCAD, without violating the declarative semantics. General purpose functional programming languages have been doing this since the 1990's. Haskell has Monads, and F# has Computation Expressions.

The real question is whether we actually want to turn OpenSCAD into a general purpose functional programming language. I think that's an open question. When I first joined the community, it was often repeated that OpenSCAD is "not a programming language". It's just a simple declarative language for defining parameterized CSG models. How much complexity do we want to add in order to make OpenSCAD into a programming language?

This paper will help people explore the question. I describe a fairly complete set of extensions for adding mutable variables while preserving declarative semantics.

## The Design

Action sequences in OpenSCAD are a syntax for writing imperative style code within the context of a purely declarative language. They describe a computation as a sequence of actions that occur in a particular order. Actions can be sequenced and combined using control flow constructs like `for`, `if` and `while`. You can define mutable variables, and incrementally update list variables. Conventional imperative algorithms can be directly expressed in OpenSCAD.

OpenSCAD remains a pure declarative language. Side effects (modifications to mutable variables) are tightly constrained so that they can't escape out of a local context. You can't define impure functions that map the same arguments onto a different result each time they are called, because it's impossible for a function to reference a global mutable variable.

This design introduces two new classes of named entity, which can be defined anywhere that variables, functions and modules can be defined:
* Mutable variables are defined using `var`, and are different from the original immutable variables.
* Procedures are defined using `procedure`, and are different from functions. A procedure executes a sequence of actions, causing side effects, and can modify external mutable variables that are passed as arguments to `var` parameters. A procedure doesn't return a value, except through `var` parameters.

Here is an imperative style factorial function:
```
function factorial(n) = valof {
  var result := 1;
  for (i = [1:n])
    result := result * i;
  return result
};
```

`valof { ... }` is a new kind of expression. It contains an action sequence which is executed in imperative order. It can occur anywhere, not just in a function body.

Here is an imperative style quicksort function:
```
function quicksort(list) = valof {
   var array := list;
   call sort(array, 0, len(list));
   return array;
   procedure sort(var array, left, right) {
      var index;
      call partition(array, left, right, index);
      if (left < index - 1)
         sort(array, left, index - 1);
      if (index < right)
         sort(array, index, right);
   };
   procedure partition(var array, left, right, var i) {
      i := left;
      var j := right;
      var pivot := array[floor((left + right) / 2)];
      while (i <= j) do {
         while (array[i] < pivot)
            i := i + 1;
         while (array[j] > pivot)
            j := j - 1;
         if (i <= j) do {
            var tmp := array[i];
            array[i] := array[j];
            array[j] := tmp;
            i := i + 1;
            j := j + 1;
         }
      }
   };
};
```

Here are the basic action types:
```
  var x                                  // define a mutable variable, initialize to undef
  var y := 0                             // define and initialize a mutable variable
  x := x + 1                             // mutate a variable
  a[i] := x                              // mutate a list element; a is a mutable list variable
  pi = 3.1416                            // define an immutable variable
  function f(x) = x + 1                  // define a function
  procedure p(var x, y) { action; ... }  // define a procedure
  call p(v, 42)                          // call a procedure
  let (id=expr) action
  do { action1; action2; ... }           // compound action
  if (cond) action
  if (cond) action else action
  while (cond) action
  for (..; ..; ..) action                // C-style for, as currently implemented
  for (i = list) action
  echo(...)
  assert(...)
```

Actions are legal in 4 different contexts:
 1. Within a `valof` expression, where there is an additional `return expr`
    action that must be used to return a value.
 2. Within a procedure, where there is an optional `return` action
    that can be used to exit the procedure early.
 3. At the top level, in a module definition, or in {...} for constructing geometry.
    In this context, module definitions and module calls are additional
    action types. This is a generalization of the existing statement syntax.
 4. Within a list constructor. Torsten has already unified list literals `[a,b,c]`
    with list comprehensions `[for(i=L)i]` to create generalized list constructors:
    `[a,b,for(i=L)i]`. This generalizes them further: any basic action can occur in a
    list constructor, and *expr* is an additional action that adds a new value to
    the list under construction. For example,
```
    function fibonacci(n) =
    [
       var first := 0,
       var second := 1,
       for (i = [0:n]) do {
          var next;
          if (i <= 1)
             next := i
          else do {
             next := first + second;
             first := second;
             second := next;
          };
          next   // add the value of next to the list
       }
    ];
```

In order to maintain pure declarative semantics, and ensure compatibility with OpenSCAD2, there are some restrictions.
* When a mutable variable is referenced in an expression, the current value is taken. In OpenSCAD2, this applies to anonymous function literals as well: the current value is captured each time the function literal is evaluated. (By contrast, in an imperative language, a function literal captures the variable, not the variable's current value, which results in an impure function.)
* A `valof` expression or a list constructor expression can reference an external mutable variable, but only to read it, not to write it. Expressions cannot have non-local side effects.
* Definitions (rvalue definitions `id = expr`, function, module and procedure definitions) are not permitted to reference externally defined mutable variables at all, not even to read them. A procedure can only read and write external mutable variables that are passed as explicit arguments. The meaning of a definition is independent of the current state of the mutable variables in an action sequence.
