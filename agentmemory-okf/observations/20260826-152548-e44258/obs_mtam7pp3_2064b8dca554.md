---
type: Error
title: trimesh save_image fails due to missing pyglet module
description: Rendering preview script /tmp/render_preview.py crashed on import pyglet
resource: agentmemory://observation/obs_mtam7pp3_2064b8dca554
tags: ["trimesh", "pyglet", "ModuleNotFoundError", "Python dependency missing", "error"]
timestamp: 2026-08-26T21:37:51.057260+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

A preview rendering script using trimesh crashed because the optional pyglet dependency is not installed in the active Python 3.13.2 environment. The traceback originated from scene.save_image attempting to import the windowed viewer backend. Installing pyglet or switching to an offscreen rendering backend would unblock image generation.

## Facts
- Command: cd /Users/davec/standoff_project && python3 /tmp/render_preview.py 2&>1
- Error: ModuleNotFoundError: No module named 'pyglet'
- Failure point: trimesh/viewer/windowed.py line 14, imported by trimesh/scene/scene.py save_image
- Python interpreter: /Users/davec/.pyenv/versions/3.13.2/lib/python3.13
- Scene.save_image called with resolution=(800, 800), visible=True at render_preview.py line 13
- Exit code was 0 despite the traceback being printed to stderr

## Concepts
- trimesh
- pyglet
- ModuleNotFoundError
- Python dependency missing

## Files
- `/tmp/render_preview.py`
- `/Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages/trimesh/scene/scene.py`
- `/Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages/trimesh/viewer/windowed.py`

_Importance: 5 · Confidence: 1_
