---
type: discovery
title: Skill Discovery: xtool-material-merge
description: New tool for merging xTool Studio .mxs material files
resource: agentmemory://observation/obs_mxalxohm_4832002a2168
tags: ["xTool Studio", ".mxs file structure", "material parameter schemes", "JSON manipulation", "discovery"]
timestamp: 2026-12-05T16:08:52.282472+00:00
source: agentmemory
session_id: local-43d3afcee12a02ec67b158c7f7ddcc2e25b997dce0363e8b6db955058a5e6bde
importance: 5
confidence: 1
---
# Summary

Discovered the 'xtool-material-merge' skill which provides a procedure for merging xTool Studio material files. This is necessary because xTool Studio lacks a native merge feature, and .mxs files often split parameter schemes across different exports.

## Facts
- .mxs files are ZIP containers containing manifest.json, materials/material.json, and image assets.
- The tool allows combining multiple .mxs exports (e.g., separate Cut and Score files) into a single material entry.
- Merging requires updating paraSettings, paramCount, effectCount, and the manifest snapshot.
- Prerequisites: xTool Studio 1.8+, Python 3 (json, zipfile, os, shutil).

## Concepts
- xTool Studio
- .mxs file structure
- material parameter schemes
- JSON manipulation

## Files
- `manifest.json`
- `materials/material.json`

_Importance: 5 · Confidence: 1_
