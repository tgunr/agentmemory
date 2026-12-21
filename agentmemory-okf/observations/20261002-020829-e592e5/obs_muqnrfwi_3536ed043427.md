---
type: FileRead
title: Read projects.yaml registry
description: /Users/davec/.hermes/profiles/default/projects.yaml
resource: agentmemory://observation/obs_muqnrfwi_3536ed043427
tags: ["YAML project registry", "Apple Silicon MLX quantization", "SwiftUI iOS app", "OpenSCAD parametric modeling", "venv shebang trap", "fileread"]
timestamp: 2026-10-02T07:45:12.255603+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

Read the Hermes project registry YAML, which inventories active projects across AI infrastructure, iOS development, 3D printing, and ML quantization. Notable technical details include a Python venv shebang trap in TurboQuant-MLX and a Samba mount build-path workaround in TiltPal. This file serves as a project index for the agent's memory context.

## Facts
- File lists 5+ projects: exo-cluster, TiltPal, GridFinity, TurboQuant-MLX, CarltonCrafted
- exo-cluster: Apple Silicon distributed AI cluster (Mac mini M4 + MacBook Pro M3 Pro), 10.7 GB usable memory, mDNS TCP discovery, path /Users/davec/.hermes/profiles/default/workspace/exo-cluster
- TiltPal: iOS SwiftUI auto-leveling app, SwiftPM core TiltPalCore, Samba mount build workaround with --build-path, Xcode team D8BD4M78SW
- GridFinity: OpenSCAD parametric Gridfinity port, path /Volumes/projects/GridFinity, depends on vendored threads-scad
- TurboQuant-MLX: MLX quantization for LLMs on Apple Silicon, path /Users/davec/MCP_Local/turboquant-mlx, venv shebang trap fixed via .venv/bin/python -m form, Python 3.13.9, no PyTorch
- YAML fields include name, description, category, tags, status, path, notes, created, updated

## Concepts
- YAML project registry
- Apple Silicon MLX quantization
- SwiftUI iOS app
- OpenSCAD parametric modeling
- venv shebang trap

## Files
- `/Users/davec/.hermes/profiles/default/projects.yaml`

_Importance: 3 · Confidence: 1_
