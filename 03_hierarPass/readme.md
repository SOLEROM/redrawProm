# Hierarchical dual-pass

Instead of:

Semantics + Geometry

we move to:

Global scene → Spatial layout → Local refinements

This mirrors how diffusion models, vision transformers, and even human perception work.

Solution:

    describe local regions only where needed.


Level 1 — Global Semantic Model
What the scene is.
Very compressed.

Level 2 — Global Geometry
How the scene is arranged.
Layout skeleton.

Level 3 — Local Refinement Patches
Small region-based detail descriptions.
Only where necessary.



