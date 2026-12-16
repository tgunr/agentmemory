---
type: discovery
title: Skill Discovery: xtool-material-merge
description: Documentation for merging xTool Studio .mxs files
resource: agentmemory://observation/obs_mx7e2wvz_a9454497d05d
tags: ["xTool Studio", ".mxs file format", "material merging", "JSON schema manipulation", "discovery"]
timestamp: 2026-12-03T10:05:40.991199+00:00
source: agentmemory
session_id: local-451b7e6f256757dfeb78af8aa7c0a534e38a5748d8040935d0ae91f2d910a0a1
importance: 5
confidence: 1
---
# Summary

The agent discovered a specialized skill 'xtool-material-merge' designed to consolidate xTool Studio material files. This provides a technical workflow for merging parameter schemes (Cut, Score, etc.) and their associated effect images into a single .mxs archive.

## Facts
- .mxs files are ZIP containers containing manifest.json, materials/material.json, and image assets.
- The skill is used to combine multiple .mxs exports (e.g., separate Cut and Score files) into a single material entry.
- Merging requires updating paraSettings, paramCount, effectCount, and manifest snapshots.
- Prerequisites include xTool Studio 1.8+ and Python 3.

## Concepts
- xTool Studio
- .mxs file format
- material merging
- JSON schema manipulation

## Files
- `manifest.json`
- `materials/material.json`

_Importance: 5 · Confidence: 1_
