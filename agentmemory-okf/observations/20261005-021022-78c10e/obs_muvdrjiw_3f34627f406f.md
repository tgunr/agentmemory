---
type: CommandRun
title: Test ezdxf MatplotlibBackend facecolor behavior
description: Compared white default figure against post-finalize dark facecolor render
resource: agentmemory://observation/obs_muvdrjiw_3f34627f406f
tags: ["matplotlib facecolor", "ezdxf drawing backend", "render background", "commandrun"]
timestamp: 2026-10-05T15:04:11.644509+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A quick rendering experiment compared the default white matplotlib figure with a dark background applied after draw finalization. The white render stayed mostly bright, while the post-finalize dark facecolor render became entirely non-bright, indicating facecolor timing affects the saved image background.

## Facts
- Rendered /Users/davec/Desktop/DXF/Samples/111.dxf with ezdxf Frontend and MatplotlibBackend
- Default white figure saved without facecolor arguments had bright pixel fraction 0.9519
- Setting axes and figure facecolor to #141414 after finalize, then saving with that facecolor, yielded bright pixel fraction 0.0
- Output images were written to /tmp/noface.png and /tmp/postface.png

## Concepts
- matplotlib facecolor
- ezdxf drawing backend
- render background

## Files
- `/Users/davec/Desktop/DXF/Samples/111.dxf`

_Importance: 4 · Confidence: 1_
