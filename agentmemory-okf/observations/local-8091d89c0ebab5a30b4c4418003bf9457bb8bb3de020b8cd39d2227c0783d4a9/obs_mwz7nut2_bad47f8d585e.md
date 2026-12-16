---
type: FileRead
title: Read project profiles configuration
description: Accessing ~/.hermes/profiles/default/projects.yaml
resource: agentmemory://observation/obs_mwz7nut2_bad47f8d585e
tags: ["distributed AI cluster", "SwiftUI", "OpenSCAD", "MLX quantization", "venv shebang trap", "fileread"]
timestamp: 2026-11-27T16:43:51.350718+00:00
source: agentmemory
session_id: local-8091d89c0ebab5a30b4c4418003bf9457bb8bb3de020b8cd39d2227c0783d4a9
importance: 5
confidence: 1
---
# Summary

The agent read the user's project configuration file to understand the local development environment and ongoing projects. This provides critical context regarding project paths, technologies used (MLX, SwiftUI, OpenSCAD), and specific technical debt like the TurboQuant-MLX venv issue.

## Facts
- The user has several active projects: exo-cluster, TiltPal, GridFinity, and TurboQuant-MLX.
- exo-cluster is an Apple Silicon distributed AI cluster using mDNS discovery.
- TiltPal is an iOS SwiftUI app for auto-leveling, using CoreMotion and SwiftPM.
- GridFinity is a parametric OpenSCAD implementation of the Gridfinity system.
- TurboQuant-MLX implements weight and KV-cache compression for LLMs on MLX.
- TurboQuant-MLX has a known venv shebang issue due to a directory move from /Volumes/AI/ to /Users/davec/MCP_Local/.

## Concepts
- distributed AI cluster
- SwiftUI
- OpenSCAD
- MLX quantization
- venv shebang trap

## Files
- `~/.hermes/profiles/default/projects.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx`
- `/Users/davec/Work/TiltPal`
- `/Volumes/projects/GridFinity`

_Importance: 5 · Confidence: 1_
