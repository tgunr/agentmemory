---
type: discovery
title: Inspected ezdxf drawing addon policies and Frontend constructor
description: Python introspection of ezdxf.addons.drawing enums and Frontend defaults via terminal
resource: agentmemory://observation/obs_mumm4pue_eb6bbf9e524f
tags: ["ezdxf", "DXF rendering", "BackgroundPolicy", "ColorPolicy", "Configuration", "Frontend", "Python introspection", "drawing addons", "discovery"]
timestamp: 2026-09-29T11:48:27.732014+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

A terminal introspection script enumerated ezdxf drawing addon enums and printed the Frontend constructor with its default Configuration. This reveals the available background/color rendering policies and all configurable defaults, useful for implementing or customizing DXF-to-image/vector rendering. It matters because callers can now select explicit policies and override rendering behavior reliably.

## Facts
- BackgroundPolicy members: DEFAULT=1, WHITE=2, BLACK=3, PAPERSPACE=4, MODELSPACE=5, OFF=6, CUSTOM=7
- ColorPolicy members: COLOR=1, COLOR_SWAP_BW=2, COLOR_NEGATIVE=3, MONOCHROME=4, MONOCHROME_DARK_BG=5, MONOCHROME_LIGHT_BG=6, BLACK=7, WHITE=8, CUSTOM=9
- Frontend.__init__ signature: (self, ctx: RenderContext, out: BackendInterface, config: Configuration = Configuration(...), bbox_cache: Optional[ezdxf.bbox.Cache] = None)
- Configuration defaults include pdsize=None, pdmode=None, measurement=None, show_defpoints=False, proxy_graphic_policy=SHOW(2), line_policy=ACCURATE(3), hatch_policy=NORMAL(1), infinite_line_length=20, lineweight_scaling=1.0, min_lineweight=None, min_dash_length=0.1, max_flattening_distance=0.01, circle_approximation_count=128, hatching_timeout=30.0, min_hatch_line_distance=0.0001, color_policy=COLOR(1), custom_fg_color=#000000, background_policy=DEFAULT(1), custom_bg_color=#ffffff, lineweight_policy=ABSOLUTE(1), text_policy=FILLING(1), image_policy=DISPLAY(1)
- Command exited with code 0 and no error output; all enums and the full signature were printed successfully.

## Concepts
- ezdxf
- DXF rendering
- BackgroundPolicy
- ColorPolicy
- Configuration
- Frontend
- Python introspection
- drawing addons

_Importance: 4 · Confidence: 1_
