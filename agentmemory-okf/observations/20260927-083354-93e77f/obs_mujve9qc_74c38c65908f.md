---
type: CommandRun
title: Fetched Affinity SDK modules overview documentation
description: Downloaded and parsed sdk.affinity.studio/33000/js/modules.html
resource: agentmemory://observation/obs_mujve9qc_74c38c65908f
tags: ["Affinity SDK", "modules overview", "documentation retrieval", "curl", "Python HTML parsing", "commandrun"]
timestamp: 2026-09-27T13:44:31.424450+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

The agent fetched the Affinity SDK modules overview to discover available SDK namespaces. It saved the raw HTML locally and parsed a text preview, confirming the documentation structure and a complete module list.

## Facts
- Command ran in /tmp/affinity-sdk using curl with --max-time 60 to download the Affinity SDK Modules Overview page.
- Downloaded HTML was saved to /tmp/aff-modules.html and stripped of tags with Python regex/html.unescape, printing the first 1200 characters.
- The page lists Affinity SDK modules: affinity:application, affinity:brushes, affinity:buffer, affinity:colours, affinity:commands, affinity:common, affinity:dom, affinity:fills, affinity:fonts, affinity:fs, affinity:geometry, affinity:hatches, affinity:layereffects, affinity:linestyles, affinity:network, affinity:os, affinity:raster, affinity:story, affinity:timers, and affinity:ui.
- The page identifies itself as Modules Overview in Affinity SDK documentation, with copyright 2026 Affinity and Sphinx 9.1.0.
- Command exited with code 0 and no error output.

## Concepts
- Affinity SDK
- modules overview
- documentation retrieval
- curl
- Python HTML parsing

## Files
- `/tmp/aff-modules.html`

_Importance: 3 · Confidence: 1_
