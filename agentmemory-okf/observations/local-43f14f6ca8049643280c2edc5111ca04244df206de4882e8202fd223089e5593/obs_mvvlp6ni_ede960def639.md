---
type: FileRead
title: Read project profiles configuration
description: Loading /Users/davec/.hermes/profiles/default/projects.yaml
resource: agentmemory://observation/obs_mvvlp6ni_ede960def639
tags: ["distributed AI cluster", "MLX quantization", "SwiftUI CoreMotion", "Parametric OpenSCAD", "Samba file system caveats", "fileread"]
timestamp: 2026-10-30T23:26:00.932459+00:00
source: agentmemory
session_id: local-43f14f6ca8049643280c2edc5111ca04244df206de4882e8202fd223089e5593
importance: 5
confidence: 1
---
# Summary

The user read the master projects configuration file to understand the local development environment, project locations, and specific technical caveats (like Samba bugs and venv shebang issues).

## Facts
- exo-cluster: Apple Silicon distributed AI cluster using EXO and Ollama (10.7 GB usable memory).
- TiltPal: iOS auto-leveling app using CoreMotion and SwiftUI; resides on a Samba mount (requires --build-path workaround).
- GridFinity: Parametric OpenSCAD port of Gridfinity system; depends on threads-scad.
- TurboQuant-MLX: MLX implementation of Google's TurboQuant for weight/KV-cache compression; note regarding broken venv shebangs after moving from /Volumes/AI/.
- CarltonCrafted: Custom CNC woodworking website redesign.

## Concepts
- distributed AI cluster
- MLX quantization
- SwiftUI CoreMotion
- Parametric OpenSCAD
- Samba file system caveats

## Files
- `/Users/davec/.hermes/profiles/default/projects.yaml`

_Importance: 5 · Confidence: 1_
