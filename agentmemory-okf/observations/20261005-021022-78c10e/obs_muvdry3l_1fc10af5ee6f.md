---
type: CommandRun
title: DXF monochrome render had zero bright pixels
description: Testing dark-background ezdxf rendering with explicit foreground color
resource: agentmemory://observation/obs_muvdry3l_1fc10af5ee6f
tags: ["ezdxf", "matplotlib", "DXF rendering", "ColorPolicy.MONOCHROME", "custom_fg_color", "dark background visualization", "black-on-black rendering", "commandrun"]
timestamp: 2026-10-05T15:04:30.510852+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

A diagnostic was run to test whether dark-figure rendering was drawing DXF entities black-on-black by forcing monochrome with an explicit foreground color. The configuration was accepted, but the saved image contained no pixels above the brightness threshold, indicating an invisible/all-black render. This is important for debugging the ezdxf/matplotlib dark-background visualization.

## Facts
- Ran .venv/bin/python with matplotlib Agg and ezdxf to render /Users/davec/Desktop/DXF/Samples/111.dxf modelspace using Frontend, RenderContext, and MatplotlibBackend.
- Configured Configuration(custom_fg_color='#eaeaea', color_policy=ColorPolicy.MONOCHROME); output confirmed cfg: ColorPolicy.MONOCHROME #eaeaea.
- Created an 8x8 figure at dpi 150 with facecolor '#141414', full-axes facecolor '#141414', and axis off, then saved /tmp/111_mono.png.
- Converted /tmp/111_mono.png to grayscale with PIL/numpy and computed the fraction of pixels >120 as 0.0; exit code was 0.

## Concepts
- ezdxf
- matplotlib
- DXF rendering
- ColorPolicy.MONOCHROME
- custom_fg_color
- dark background visualization
- black-on-black rendering

## Files
- `/Users/davec/Desktop/DXF/Samples/111.dxf`
- `/tmp/111_mono.png`

_Importance: 5 · Confidence: 1_
