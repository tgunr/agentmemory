---
type: discovery
title: Loaded dxf-vector-files skill for DXF colorization
description: Skill v1.0.0 (MIT, hermes-curator) covering ezdxf inspection, recoloring, and raster previews
resource: agentmemory://observation/obs_mx90h8rx_2e7dc6769ff5
tags: ["DXF vector drawings", "ezdxf", "per-entity colorization", "SPLINE flattening", "raster preview rendering", "non-destructive file variants", "Agg backend", "discovery"]
timestamp: 2026-12-04T13:20:27.309398+00:00
source: agentmemory
session_id: local-055bbd7cf9eb875d3d657f2d69a9ce1e06cb55e11f1d881b45bd9d79ce7d96ee
importance: 3
confidence: 1
---
# Summary

The agent loaded the dxf-vector-files skill to learn how to inspect, recolor, and transform CAD/laser/CAM DXF drawings with ezdxf. The doc details file-type detection, entity surveying, per-entity true-color schemes, preview rendering, and non-destructive variant naming that avoids clobbering originals referenced by slicers and print queues.

## Facts
- Skill name: dxf-vector-files, version 1.0.0, author hermes-curator, license MIT; tags: dxf, ezdxf, cad, vector, colorize, preview; related skills: openscad-printable, openscad-cad.
- Uploaded "images" may actually be DXF files stored under image extensions in /Users/davec/.hermes/images/; detect with file/head strings (ASCII DXF shows SECTION/HEADER/ENTITIES, binary DXF shows AutoCAD Binary DXF) — never run PIL/OpenCV on DXF since it is a vector database, not pixels.
- Structure survey via ezdxf.readfile and Counter of entity types in modelspace, including closed SPLINE detection, drawing extents, and current colors; a monochrome drawing (e.g. ACI 250 near-white) can only be differentiated per entity.
- Colorize per entity with true color using ezdxf.colors.rgb2int, setting e.rgb=(r,g,b) or e.dxf.color=rgb2int((r,g,b)); schemes: by closed-outline size (plasma), centroid position (viridis), or seeded random pastels; generate one DXF per scheme.
- Render previews with ezdxf.addons.drawing (RenderContext + MatplotlibBackend), flattening SPLINEs via spline.flattening(distance, segments); use a dark background when source colors are light, since near-white ACI 250 on white looks empty.
- Verify round-trip by re-reading the saved DXF and re-rendering from it; deliver non-destructive variants named <name>_colorized_<scheme>.dxf alongside the original because slicer profiles and print queues reference original filenames; show previews inline and attach DXFs via MEDIA:.
- Batch-render folders of DXF/SVG/raster designs to web thumbnails using ezdxf.addons.drawing on the Agg backend with matplotlib.use("Agg") before importing pyplot, keeping nothing copied into the webroot.

## Concepts
- DXF vector drawings
- ezdxf
- per-entity colorization
- SPLINE flattening
- raster preview rendering
- non-destructive file variants
- Agg backend

## Files
- `/Users/davec/.hermes/images/`

_Importance: 3 · Confidence: 1_
