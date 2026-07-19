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

## Monochromatic volumetric coloring
Each point in the model has an unambiguous color/material. Union overlaps are either disallowed or yield one color or the other.

# Interim Thoughts
I have long thought that monochromatic volumetric coloring was the holy grail of multi-color/multi-material processing.  However, slicers know how to interleave 