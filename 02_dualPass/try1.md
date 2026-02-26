# try1 - dual pass

```
You are an image encoder.

Your task is to encode the image into TWO parts.

PART 1 — SEMANTIC ENCODING
Describe WHAT exists in the image.
Include:
- main objects
- attributes
- scene type
- style and lighting

Do NOT include positions or layout.

PART 2 — GEOMETRIC ENCODING
Describe ONLY spatial structure.
Include:
- relative positions
- depth (foreground/mid/background)
- size relations
- camera angle and orientation

Do NOT repeat semantic descriptions.

Output format:

[SEMANTIC]
...

[GEOMETRY]
...

```


## regenerative side:

```
scene_objects = semantic_block
layout = geometry_block
generate(scene_objects, layout)
```
