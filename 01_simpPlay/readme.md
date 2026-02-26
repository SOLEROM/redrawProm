#

## modeA - baseline

```
Describe everything visible in the image in detail.

Include:
- all objects
- colors
- relative positions
- background elements
- lighting
- textures

Do not summarize.
```

Expected:

    longest output

    highest reconstruction potential

    worst compression ratio


## Mode B — Object inventory

```
Describe the image as a structured object list.

Format:
Object: attributes, location.

Focus only on clearly visible objects.
Avoid narrative.
```

## Mode C — Scene semantic summary

```
Describe the scene in 3-5 sentences.

Capture:
- main subjects
- spatial layout
- dominant colors
- overall setting

Ignore minor details.
```

##  Mode D — Minimal semantic encoding

```
Describe the image in ONE sentence.

Include only the most important semantic meaning.
```


##  Mode E — Token budget controlled

```
Describe the image using MAXIMUM 30 tokens.
Prioritize key semantic information.

```

## Mode F — Reconstruction-oriented encoding

```
Describe the image so another AI can recreate it.

Prioritize:
- composition
- subject positions
- camera angle
- style
- lighting

Avoid unnecessary detail.

```


stable ordering rule:
```
Describe from top-left to bottom-right.
```


