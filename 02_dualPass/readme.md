# About

single-pass descriptions may be inefficient ; When a model describes an image normally, it mixes:
    what things are (semantics)
    where they are (geometry)
    appearance/style
    relations

produces two outputs:
Pass A — Semantic Encoding

Goal:

Describe what exists independent of exact layout.

Think:

    symbolic scene understanding

Contains:

    objects

    categories

    attributes

    scene type

    style

Avoid:

    precise positions

    coordinates

    camera geometry

Pass B — Geometric Encoding

Goal:

Describe spatial structure only.

Think:

    layout graph / scene topology

Contains:

    relative positions

    depth

    camera angle

    scale relationships

    orientation

Avoid:

    repeating semantic details.


## exmaple

Semantics compress extremely well:

"dog, person, beach, sunset"

Geometry compresses differently:

dog right foreground
person center midground
sun low horizon



