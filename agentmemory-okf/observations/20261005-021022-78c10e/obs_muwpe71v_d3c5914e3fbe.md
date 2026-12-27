---
type: Error
title: Failed terminal call: wrong parameter for Python DXF recolor
description: Attempted ezdxf/matplotlib cyan render of 111.dxf
resource: agentmemory://observation/obs_muwpe71v_d3c5914e3fbe
tags: ["ezdxf", "matplotlib", "DXF rendering", "MatplotlibBackend", "terminal parameter error", "error"]
timestamp: 2026-10-06T13:17:30.541297+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 2
confidence: 1
---
# Summary

A terminal call tried to run a Python snippet to recolor an ezdxf/matplotlib rendering of 111.dxf to cyan, but it failed immediately because the terminal tool received a code parameter instead of a shell command in command. No DXF render or /tmp/111_cyan.png was produced by this call.

## Facts
- The terminal tool received a code parameter but expects a shell command in command; the error suggested execute_code(code=...) for Python or terminal(command=...) for shell.
- The intended Python snippet would render /Users/davec/Desktop/DXF/Samples/111.dxf using matplotlib Agg, ezdxf Frontend, RenderContext, and MatplotlibBackend.
- The intended recolor set PathPatch edge colors and Line2D colors to cyan #00FFFF on a dark #141414 background and save /tmp/111_cyan.png.
- It intended to calculate a cyan pixel fraction from the saved RGB image using green and blue above 150 and red below 150.
- The call failed before execution, so no render or image output was produced by this attempt.

## Concepts
- ezdxf
- matplotlib
- DXF rendering
- MatplotlibBackend
- terminal parameter error

## Files
- `/Users/davec/Desktop/DXF/Samples/111.dxf`
- `/tmp/111_cyan.png`

_Importance: 2 · Confidence: 1_
