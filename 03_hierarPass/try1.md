# MASTER HIERARCHICAL PROMPT

```
You are an image encoder.

Encode the image using three levels.

LEVEL 1 — GLOBAL SEMANTIC
Describe what exists in the scene.
Include:
- main subjects
- environment
- style
- lighting mood

Keep concise.

LEVEL 2 — GLOBAL GEOMETRY
Describe spatial layout:
- camera angle
- depth structure
- object arrangement
- horizon and orientation

Do not repeat semantic attributes.

LEVEL 3 — LOCAL PATCH REFINEMENT
Divide the image into up to 5 important regions.
For each region:
- give a short location label
- describe only local details missing from global description.

Format:

[SEMANTIC]
...

[GEOMETRY]
...

[PATCHES]
Patch 1 (top-left):
...
Patch 2 (center):
...

```
