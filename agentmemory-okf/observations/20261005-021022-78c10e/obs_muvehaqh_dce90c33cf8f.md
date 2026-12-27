---
type: discovery
title: Loaded dxf-colorize skill for DXF colorization
description: Reference for per-shape DXF coloring for UV printing, pen plotting, laser work, and CAD viewing
resource: agentmemory://observation/obs_muvehaqh_dce90c33cf8f
tags: ["DXF colorization", "CAD", "UV printing", "pen plotting", "ezdxf", "graph coloring", "adjacency detection", "SOLID HATCH", "discovery"]
timestamp: 2026-10-05T15:24:13.292908+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 6
confidence: 1
---
# Summary

The dxf-colorize skill documents a non-destructive Python CLI for assigning per-shape colors in DXF drawings for UV printing, pen plotting, laser work, and CAD viewing. It covers mode selection, palette and gradient behavior, hatch fills, adjacency rules, and several known false-positive pitfalls. This is useful because correct colorization depends on avoiding nested-mask and path-intersection adjacency errors while preserving the source file.

## Facts
- Skill name is dxf-colorize, version 1.0, author davec, MIT license; tags include dxf, cad, uv-printing, color, plotting; related skills are openscad-printable and dxf-vector-files.
- CLI is /Users/davec/usr/bin/dxf-colorize, symlinked as ~/bin/dxf-colorize and on PATH; requires Python 3 with ezdxf, matplotlib, numpy, and pillow, with scipy optional for faster adjacency.
- Tool is non-destructive: source DXF is never modified; outputs are base_colorized.dxf, base_print.png, base_print.pdf, and base_preview.png next to the source or in --outdir.
- Modes: unique default assigns every shape a distinct vibrant golden-angle hue; palette cycles a fixed vibrant 16-color palette with graph coloring so touching shapes never share a color; size and viridis use colormaps by area or position; ramp uses a spatial gradient with --ramp-colors and --ramp-rate, defaulting to indigo to azure to aqua; solid fills all shapes with --color default #FF3355; outline renders PNG-only with dark #0D1117 background and cyan-tinted #00E6D2 lines, while the DXF keeps the outline tint as true colors.
- --hatch adds SOLID HATCH fills so the colorized DXF shows filled shapes in CAD viewers; DXF outlines otherwise carry color only and fills are a render artifact.
- Palette adjacency treats outlines closer than 0.6% of drawing extent as touching using a KD-tree on subsampled boundary points, with scipy when available; assigns big to small, each shape takes the least-used palette color not used by a neighbor, falling back to k%P when the graph saturates; verify line prints show distinct fill colors found in the print PNG.
- --ramp-rate PCT sets the 50% transition point with t = g^(rate/50), so 50 is linear, 25 changes front-loaded into the first quarter, and 75 is back-loaded; --symmetrical detects a mirror-symmetry axis by matching mirror counterparts on centroids and areas, sweeps each side outward from the axis, gives mirrored shapes identical colors, gives axis shapes the first stop and outermost shapes the last, and errors clearly if the drawing is asymmetric.
- --palette accepts comma-separated hex values or a text file with one hex per line; any hex or CSS color name works for --palette, --ramp-colors, and --color; --color-names prints the built-in palette by default, and --color-names all lists all 148 CSS color names with swatches.
- Gotchas: a nested or enclosed shape's filled mask covers shapes inside its holes, so raster-mask overlap is wrong adjacency for nested art and outline-distance adjacency should be used; matplotlib.path.intersects_path gives false positives on dense self-intersecting fractal paths and should not be used for adjacency.

## Concepts
- DXF colorization
- CAD
- UV printing
- pen plotting
- ezdxf
- graph coloring
- adjacency detection
- SOLID HATCH

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 6 · Confidence: 1_
