# Rationale for Proposal
Multi-color / multi-material 3d printers have become common.  OpenSCAD has no direct support for them.  There have been a number of “external” approaches, none of which are clean and easy to use.  We need to come up with a good integrated answer.

## Terminology
* part: a component of the model that is separable from other parts even in the rendered output file(s).
* face coloring: a scheme where each face of a shape may have a different color.  OpenSCAD does not directly support face coloring - you cannot explicitly give different colors to different faces of a primitive shape - but union, difference, and intersection can all yield shapes where faces have different colors. Note that face coloring says nothing about the color of the **interior** of the shape.
* volumetric coloring - a scheme where the color of the interior of a shape is well-defined.  By default, the color of the faces would probably be implied by the color of the interior.
* modifier volume.  A component of the resulting model that does not directly contribute to the final result, but instead is used by the slicer (either through slice-time configuration or through metadata) to change the settings for the portions of the model it overlaps.

# Requirements
* Generate a multi-part output.
* Include (optional) metadata describing each part.
  * Metadata that translates into exported-file metadata (e.g. part names, color hints, slicer settings, creator information).
  * Metadata that translates into arbitrary exported-file metadata (that is, for an export format that allows for user-defined metadata).
  * Note:  not all export formats will support all pieces of metadata; the export process may discard some metadata.
* Allow overlapping parts, to support slicer interleaving of materials and use as modifier volumes.
* Initial export support
  * Export to multiple STLs with names derived from part names.
    * Sanitize!
  * Export to multi-part 3MF.
* Not breaking Lazy Union workflows (yet).

# Non-Requirements
* Mapping color() to part metadata.
* Compatibility with Lazy Union workflows.  (That is, if you built a model for a Lazy Union workflow, it doesn't have to work with the parts() workflow, and will not work if only parts() and not LU is enabled.)

# Comparing Basic Approaches
## Lazy Union
Lazy union strategies are totally “hidden”; there is no explicit markup in the language denoting separable parts. If anything, it’s the other way ‘round: you must explicitly union any subassemblies that you intend to be inseparable in the final output.

My understanding is that LU was originally intended purely as an optimization, to avoid a very expensive final top-level union. By that metric, it caused more problems (cite needed) than it solved.  However, when used carefully it can yield rendered models with separable parts.

It yields results incompatible with stock OpenSCAD - in particular, a "for" loop inside an intersection will intersect the results individually, rather than the union of the results.  Similar, a "for" as the first child of a difference will misbehave.

Because it is totally hidden there is no opportunity to specify metadata (material, color, processing options) for the parts.

Because it is totally hidden, it yields results incompatible with previous results - trivial cases yield a multi-part model where there would previously have been a single monolithic model.

Resulting STLs can be, on their face, invalid.  There can be faces left inside volumes.  I don't think a single STL file can unambiguously represent a multi-part model with overlapping parts.

## DIY with multiple runs
Many people have built systems where an external program - typically a shell script - and an OpenSCAD program cooperate to determine how many runs are required, and to run the OpenSCAD program the appropriate number of times, extracting one subcomponent during each run.

This strategy has two distinct problems:
* It works only from the CLI, not from the GUI.  (OK, you could do something similar using the Customizer or changing a control variable, but it would be even more tedious, not at all automated.)
* It will generate N separate mesh files; it cannot (without additional post-processing) generate a single 3MF for the entire multi-part model.

## Face coloring
Slicers do it, why can’t we? Interior results are unspecified and probably unspecifiable.

## Monochromatic volumetric coloring
Each point in the model has an unambiguous color/material. Union overlaps are either disallowed or yield one color or the other.  (Rules for other operations need to be defined but are generally straightforward.)

## Parts - each in its own universe, not interacting with others.
Generate N mostly-independent models, which might or might not overlap.
* Perhaps there would be an "exclusive" option that would cause unions of parts to exclude overlaps, with one part "winning".

# Interim Thoughts
I have long thought that monochromatic volumetric coloring, each point having exactly one color (or material, or slicing settings) was the holy grail of multi-color/multi-material processing.  However, slicers know how to interleave filament in overlapping volumes, creating much stronger connections than monochromatic "butt joints" would create. In addition, it can be desirable to define "modifier" volumes, e.g. to change slicer settings in a designated volume. Between those two things it now seems clear that  overlaps have an important role in the picture. That puts responsibility on the designer to have overlaps that are big enough to form good joints, but not so big as to cause other problems.

# Proposal:  Generate N mostly-independent parts
```
part("box") cube(10);
part("ball") sphere(10);
```
would generate the obvious CSG tree, which would then be processed to yield two independent models with names "box" and "ball".  Exactly how those two models would be exported would be determined by the exporter.  The 3MF exporter would generate two named 3MF objects (parts?).  The STL exporter would generate two files, probably offering a UI where the user would supply a prefix and the name would be a suffix. (Note:  needs to be sanitized.)

## Basic semantics

Previewing is unaffected (though one could imagine a feature where one could select only some of the parts to be displayed).

Rendering would yield N meshes, one for each unique part name.  (Thus `part("A") cube(); part("B") sphere(); part("A") cylinder();` would yield two parts A and B.)  (Whether it does this by scanning the CSG tree N times, each time rendering a particular part, or by scanning it once and generating N meshes in parallel, is left as an implementation detail.)

Perhaps there should be an argument that makes the parts "exclusive", so that
```
union() {
    part("A") cube();
    part("B") sphere();
}
```
yields a cube, and part B yields a sphere less a cube.  (Or vice versa.)  Perhaps exactly one part in a union is allowed to have this option, and it "wins".

## Unnamed parts

The top level yields a part with its name being the empty string.  Note that part("") can be used to explicitly add to the top-level part.

## Unique parts
part() with no name would generate a unique name for the part.  (Note:  each time this part() is evaluated would yield a different name, so putting it into a loop yields multiple parts.)

# Metadata

part() nodes could be augmented with as-yet-undefined named arguments that are carried through to the CSG node and the resulting mesh and thence processed as appropriate by the exporters.  There would probably be a top-level namespace that specified the argument name, and the actual arguments would often or always be objects with components that specify the detailed data.  For instance, a top-level argument might specify 3MF-specific controls, with the individual controls supplied as object members.

On the one hand, it would be desirable to check that the names are all known, to detect typos.  On the other hand, future-proofing suggests ignoring unknown names, so that a model supplying "new" metadata can still run on an older OpenSCAD release.  Perhaps there should be checking, with a "release" option that allows a particular item to be acceptable even if unknown.

It is not clear what to do when two part() calls with the same name specify different metadata.  Perhaps the metadata contributes to the actual unique identifier, so that those two calls would generate two parts.  Best might be if the metadata is required to be identical or present on only one part() call.  (I'm leaning toward "present on only one part()".)

## Devilish details

Q.  What does it mean to have nested parts?
```
part("A") {
    cube();
    part("B") sphere();
}
```
A.  The sphere is a separate part, just as if it had been outside part("A").  This allows drawing part boundaries independently of the natural representation of the model's shape.  Note that a second part("A") nested inside B would contribute to A, not B.  In particular, it would allow BOSL2-style attachment designs, where the children are defined relative to the parent but contribute to different parts.

Q.  What if part() is used in a difference() or intersection()?
A.  Let's consider individual cases...

Q.  What if part() is used as the positive input in a difference?
```
difference() {
    union() {
        part("A") sphere();
        part("B") cylinder();
    }
    cube();
}
```
A.  Do the subtraction independently for each part in the positive child.  The resulting part A is the sphere minus the cube, and part B is the cylinder minus the cube.  Use case:  cross-section view of a multi-part model.

Q.  What if it's in the negative part?
```
difference() {
    cube();
    part("A") sphere();
}
```
A.  Ignore the part() node; do the subtraction.  (More generally, union all of the parts in the negative children, and subtract them from the positive child.)  Use case:  removing a multi-part subassembly from a larger subassembly.  (But:  is this a real use case?  You would almost always want to remove something slightly larger than the multi-part assembly.)

Q. Or intersection?  Remember that intersection should be commutative and associative.
```
intersection() {
    cube();
    part("B") sphere();
}
```
A.  Do the intersection.  Part B is the intersection of the cube and the sphere.  (NEEDSWORK:  but what if there are multiple named parts in the intersection?  Maybe it would be better to say that the top-level part gets the intersection, and part B gets a sphere.  Or maybe ignore part specifications in children of intersections.  Consider also what it might mean if the part() is nested inside the direct child.)  Use case:  cross-sections of multi-part assemblies.
  
Q.  What if part() is used in a child of a user module?
```
module distribute(space) {
    for (i = [0:$children-1]) translate([i*space,0,0]) children(i);
}
distribute(10) {
    cube();
    part("B") sphere();
}
```
A.  I don't think this requires special definition, because the generated CSG tree is straightforward; all of the magic is in how the CSG tree is processed.

Q.  What about transformations above the part node?
```
translate([0,0,10]) part("A") cube();
for (i=[0:9]) translate([i*10,0,0]) part("B") sphere();
```
A.  All of the transformation above the part node *would* apply, so this would generate a part A with a cube 10 units above the origin, and a part B with ten spheres spread along the X axis.

Q.  What about non-transformation operations other than union/difference/intersection, e.g. hull, minkowski, projection?
A.  NEEDSWORK.  Maybe the rule is that the only thing that affects a part is transformation, that anything else doesn't affect it.  But:  that would mean you couldn't do cutaways of assemblies with embedded parts.  Maybe part() is ignored inside anything other than an (explicit or implicit) union.  I think hull and minkowski end up needing to union the parts in the subassemblies.  projection() could yield a multi-part result, one part for each part in its children.

Q.  What about the ! modifier?
```
whatever() ! part("A") cube();
```
```
whatever() part("B") ! cube();
```
A.  Consider only the subtree under the !.  The first is equivalent to a model that contains only `part("A") cube();`, while the second is equivalent to a model that contains only `cube();`.

## Open Questions
* Importing a 3MF could naturally import separate parts.  Should it?  Should there be an option to import them separately, versus unioning them?  Would it be compatible to import a 3MF as multiple parts?  If you have a 3MF that contains one named part, should it import as a not-yet-named assembly, or should it import as a named part?
* Should there be an un-part operation, that takes a subassembly that is multiple parts and unions them into a single not-yet-named part?

## Implementation notes
I started out thinking that there were two basic strategies:
* Walk the CSG tree once for each part, excluding the other parts.
* Walk the CSG tree once, accumulating geometry into one mesh per part.

I started to implement the first, and realized a problem:  it doesn't play nice with caching.  Caching assumes that a particular CSG subtree will always yield the same mesh, but with parts in the picture that's not true - each pass will yield different results for the same subtree.  So, absent significant work on caching, that's a non-starter.

The second is more caching-friendly, but there are still cache concerns.  As you're walking the tree, you cannot carry the part designation down and "brand" the meshes with their part designation as you create them, because that would cache wrong:
```
module x() { ... complicated stuff ... }
part("foo") x();
part("bar") x();
x();
```
If you carry the part designation down, the first call to x() would yield a cache entry for the complicated stuff, *with* the "foo" part designation, and that would be the wrong answer for the second and third calls.

I think the part designation can only be applied on the way up, in the "postfix" call.  At any point in the tree, the current mesh collection consists of a possibly-empty map of part->mesh, plus a possibly-empty unnamed mesh.  (Note that the unnamed mesh here is different from a top-level unnamed mesh, which I've said above has a name of "".)  A PartNode applies the part designation to the unnamed mesh from its children, so that its result is an augmented part->mesh map, plus an empty unnamed mesh.  That way each subtree always generates the same (cacheable) result.  In the example above, the group() node corresponding to x() would always contain the same mesh(es); it is only in the parent part() node that it gets transformed by adding the part designation.

