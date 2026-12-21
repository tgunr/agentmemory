---
type: CommandRun
title: DXF submodules show uncommitted changes
description: Checked dirty status of three submodules under ~/Desktop/DXF
resource: agentmemory://observation/obs_mw9pj6d6_f2b7af09b368
tags: ["git submodule", "dirty working tree", "version control", "commandrun"]
timestamp: 2026-11-09T20:22:05.557922+00:00
source: agentmemory
session_id: local-e9faad17b851415562080c7ac786bbf23870d766696441da958c3ce6b4883667
importance: 4
confidence: 1
---
# Summary

The terminal command checked git status for three submodules in ~/Desktop/DXF. All three show uncommitted changes: dxf-quicklook has a modified Info.plist, image-classifier has modified source/config files plus build artifacts, and inlay-colorizer has untracked Vercel build output. The submodule commits are 905bfdc, cf29e9b, and 77398e5 respectively.

## Facts
- dxf-quicklook: modified modern/PreviewExtension/Info.plist, HEAD 905bfdc "feat: publish dxf quick look sources"
- image-classifier: modified AGENTS.md and src/components/pattern-desk.tsx, untracked .vercel output files, HEAD cf29e9b "Changes to run locally"
- inlay-colorizer: untracked .vercel output function chunk/library files only, HEAD 77398e5 "Changes to run locally"
- All three submodules have uncommitted changes requiring attention

## Concepts
- git submodule
- dirty working tree
- version control

## Files
- `~/Desktop/DXF/dxf-quicklook`
- `~/Desktop/DXF/image-classifier`
- `~/Desktop/DXF/inlay-colorizer`

_Importance: 4 · Confidence: 1_
