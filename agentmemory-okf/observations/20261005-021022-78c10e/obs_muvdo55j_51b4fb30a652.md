---
type: discovery
title: ezdxf Frontend API signature and Configuration fields
description: Inspected ezdxf.addons.drawing.frontend.Frontend.__init__ and Configuration dataclass
resource: agentmemory://observation/obs_muvdo55j_51b4fb30a652
tags: ["ezdxf drawing frontend", "rendering configuration", "discovery"]
timestamp: 2026-10-05T15:01:33.073361+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

Inspected the ezdxf drawing Frontend constructor and Configuration dataclass to determine how to configure rendering. Frontend accepts a RenderContext, backend, optional Configuration, and optional bbox cache. Configuration exposes many policy and rendering parameters with sensible defaults.

## Facts
- Frontend.__init__ signature: (ctx, out, config=Configuration(...), bbox_cache=None)
- Configuration is a dataclass with fields: pdsize, pdmode, measurement, show_defpoints, proxy_graphic_policy, line_policy, hatch_policy, infinite_line_length, lineweight_scaling, min_lineweight, min_dash_length, max_flattening_distance, circle_approximation_count, hatching_timeout, min_hatch_line_distance, color_policy, custom_fg_color, background_policy, custom_bg_color, lineweight_policy, text_policy, image_policy
- Default policies: proxy_graphic_policy=SHOW, line_policy=ACCURATE, hatch_policy=NORMAL, color_policy=COLOR, background_policy=DEFAULT, lineweight_policy=ABSOLUTE, text_policy=FILLING, image_policy=DISPLAY
- Policy enums available in ezdxf.addons.drawing.config: BackgroundPolicy, ColorPolicy, HatchPolicy, ImagePolicy, LinePolicy, LineweightPolicy, ProxyGraphicPolicy, TextPolicy

## Concepts
- ezdxf drawing frontend
- rendering configuration

_Importance: 4 · Confidence: 1_
