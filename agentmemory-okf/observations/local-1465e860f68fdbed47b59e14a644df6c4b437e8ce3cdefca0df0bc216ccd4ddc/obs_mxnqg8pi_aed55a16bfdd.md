---
type: FileRead
title: Read render_panels.py via SSH
description: Examining the panel design gallery renderer logic
resource: agentmemory://observation/obs_mxnqg8pi_aed55a16bfdd
tags: ["thumbnail generation", "CAD rendering", "ezdxf", "matplotlib backend", "rsvg-convert", "manifest generation", "fileread"]
timestamp: 2026-12-14T20:36:17.046930+00:00
source: agentmemory
session_id: local-1465e860f68fdbed47b59e14a644df6c4b437e8ce3cdefca0df0bc216ccd4ddc
importance: 5
confidence: 1
---
# Summary

The user retrieved the source code for the panel design renderer via SSH. This script is responsible for generating web-ready thumbnails and a JSON manifest from a live design library of CAD and vector files.

## Facts
- The script resides at /opt/panelrender/render_panels.py on remote host 10.1.2.1
- It renders previews from /beta/design/Laser/Panels/Categories into /beta/design/PanelWebcache
- Supported formats: .dxf (ezdxf/matplotlib), .svg (rsvg-convert), and standard raster formats (Pillow)
- The gallery uses an Apache Alias to serve files from the cache directory
- Outputs a manifest.json and PNG thumbnails

## Concepts
- thumbnail generation
- CAD rendering
- ezdxf
- matplotlib backend
- rsvg-convert
- manifest generation

## Files
- `/opt/panelrender/render_panels.py`

_Importance: 5 · Confidence: 1_
