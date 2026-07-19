# Rationale for Proposal
Multi-color / multi-material 3d printers have become common.  OpenSCAD has no direct support for them.  There have been a number of “external” approaches, none of which are clean and easy to use.  We need to come up with a good integrated answer.

## Terminology
* part: a component of the model that is separable from other parts even in the rendered output file(s).
* face coloring: a scheme where each face of a shape may have a different color.  OpenSCAD does not directly support face coloring - you cannot explicitly give different colors to different faces of a primitive shape - but union, difference, and intersection can all yield shapes where faces have different colors. Note that face coloring says nothing about the color of the **interior** of the shape.
* volumetric coloring - a scheme where the color of the interior of a shape is well-defined.  By default, the color of the faces would probably be implied by the color of the interior.

# Comparing Basic Approaches
## Lazy Union
Lazy union strategies are totally “hidden”; there is no explicit markup in the language denoting separable parts. If anything, it’s the other way ‘round: you must explicitly union any subassemblies that you intend to be inseparable in the final output.

My understanding is that LU was originally intended purely as an optimization, to avoid a very expensive final top-level union. By that metric, it caused more problems (cite needed) than it solved.  However, when used carefully it can yield rendered models with separable parts.

Because it is totally hidden there is no opportunity to specify metadata (material, color, processing options) for the parts.

Because it is totally hidden, it yields results incompatible with previous results - trivial cases yield a multi-part model where there would previously have been a single monolithic model.

Resulting STLs can be, on their face, invalid.  There can be faces left inside volumes.

## Face coloring
Slicers do it, why can’t we? Interior results are unspecified and probably unspecifiable.
NEEDSWORK

## Monochromatic volumetric coloring
Each point in the model has an unambiguous color/material. Union overlaps are either disallowed or yield one color or the other.  (Rules for other operations need to be defined but are generally straightforward.)

## Parts - each in its own universe, not interacting with others.
Generate N mostly-independent models, which might or might not overlap.

# Interim Thoughts
I have long thought that monochromatic volumetric coloring, each point having exactly one color (or material, or slicing settings) was the holy grail of multi-color/multi-material processing.  However, slicers know how to interleave filament in overlapping volumes, creating much stronger connections than monochromatic "butt joints" would create. In addition, it can be desirable to define "modifier" volumes, e.g. to change slicer settings in a designated volume. Between those two things it now seems clear that  overlaps have an important role in the picture. That puts responsibility on the designer to have overlaps that are big enough to form good joints, but not so big as to cause other problems.

# Proposal:  Generate N mostly-independent parts
```
part("box") cube(10);
part("ball") sphere(10);
```
would generate the obvious CSG tree, which would then be processed to yield two independent models with names "box" and "ball".  Exactly how those two models would be exported would be determined by the exporter.  The 3MF exporter would generate two named 3MF objects (parts?).  The STL exporter would generate two files, probably offering a UI where the user would supply a prefix and the name would be a suffix. (But:  needs to be sanitized.)

## More detailed semantics
Previewing is unaffected (though one could imagine a feature where one could select only some of the parts to be displayed).

Rendering would yield N meshes, one for each unique part name.  (Thus `part("A") cube(); part("B") sphere(); part("A") cylinder();` would yield two parts A and B.)  (Whether it does this by scanning the CSG tree N times, each time rendering a particular part, or by scanning it once and generating N meshes in parallel, is left as an implementation detail.