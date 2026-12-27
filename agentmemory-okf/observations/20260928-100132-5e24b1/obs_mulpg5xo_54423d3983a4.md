---
type: Observation
title: Loaded DXF vector files skill for ezdxf recolor and preview
description: Skill documentation for inspecting, recoloring, and previewing DXF drawings
resource: agentmemory://observation/obs_mulpg5xo_54423d3983a4
tags: ["ezdxf", "DXF vector drawings", "CAD colorization", "entity-level RGB true color", "SPLINE flattening", "ezdxf.addons.drawing MatplotlibBackend", "LLM classification feature digest", "non-destructive DXF variants", "observation"]
timestamp: 2026-09-28T20:33:34.473763+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 5
confidence: 1
---
# Summary

The agent loaded the dxf-vector-files skill, which provides an ezdxf workflow for inspecting, recoloring, and previewing DXF vector drawings. It emphasizes identifying the true file type before image tools, entity-level colorization, round-trip verification, and non-destructive variant outputs. It also includes a method to classify DXF geometry through a numeric feature digest sent to an LLM instead of raw DXF text.

## Facts
- Skill dxf-vector-files version 1.0.0 by hermes-curator, MIT license, covers inspecting, recoloring, and transforming DXF drawings with ezdxf and detecting DXF-as-image.
- Chat uploads may land in /Users/davec/.hermes/images/ with an image extension even when the file is actually DXF. Identify the real type with file COMMAND on the path and head -c 2000 on the path piped to strings; ASCII DXF shows SECTION/HEADER/ENTITIES markers and binary DXF shows AutoCAD Binary DXF. Never run PIL or OpenCV on a DXF because it is a vector database, not pixels.
- Survey structure with ezdxf.readfile(path), doc.modelspace(), and Counter(e.dxftype() for e in msp.query('SELECT_ALL')); record entity types, closed versus open SPLINE counts, drawing extents, and current colors. A monochrome drawing can use one ACI color, e.g. 250 near-white, and must be differentiated per entity.
- Colorize per entity with true color: from ezdxf.colors import rgb2int, then set e.rgb = (r, g, b) or e.dxf.color = rgb2int((r,g,b)). Generate one DXF per color scheme.
- Useful per-shape schemes: by size, rank closed outlines by flattened area and apply a colormap such as plasma; by position, use centroid gradient with a colormap such as viridis; random seeded pastels are decorative.
- Preview as raster: a SPLINE cannot be stroked directly by matplotlib, so flatten it with spline.flattening(distance, segments) to points and draw patches, or render faithfully with ezdxf.addons.drawing using RenderContext and MatplotlibBackend. Render on a dark background when source colors are light, since a near-white drawing on a white preview looks empty.
- Verify the round-trip by re-reading the saved DXF, confirming per-entity colors differ, and re-rendering a preview from that saved file. Assigning colors to a doc that was never saved or saving before assigning both look like colorization did nothing.
- Deliver variants never the original: write <name>_colorized_<scheme>.dxf alongside the source, show previews inline, attach DXFs via MEDIA:, and let the user pick a scheme. This follows a standing non-destructive rule for CAD/STL work because slicer profiles and print queues reference original filenames.
- For LLM classification, reduce the DXF locally to a numeric feature digest with ezdxf and send that digest in one chat-completions request asking for strict JSON; never paste raw DXF text because geometry has thousands of group-code lines. Flatten blocks before computing features: modelspace may contain one INSERT that expands to hundreds of splines, so digesting the un-exploded file can report 1 entity and produce guesswork. Use insert.explode() as the entity method and avoid importing ezdxf.explode inside a function; references/llm-classification.md has the full field list, prompt contract, router-metadata handling, and pitfalls.

## Concepts
- ezdxf
- DXF vector drawings
- CAD colorization
- entity-level RGB true color
- SPLINE flattening
- ezdxf.addons.drawing MatplotlibBackend
- LLM classification feature digest
- non-destructive DXF variants

## Files
- `references/llm-classification.md`

_Importance: 5 · Confidence: 1_
