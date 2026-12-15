---
type: CommandRun
title: List tracked files in repository
description: git ls-files via terminal
resource: agentmemory://observation/obs_mwupec9i_8dd918a9c8a6
tags: ["git file tracking", "project structure", "commandrun"]
timestamp: 2026-11-24T13:01:29.622315+00:00
source: agentmemory
session_id: 20260806_084129_e170ed
importance: 2
confidence: 1
---
# Summary

The agent listed all files currently tracked by git in the repository to understand the project structure. This excludes the compiled output to focus on source code and assets.

## Facts
- Command executed: git ls-files | grep -v 'output/CameraGrid.app'
- Project directory: /Volumes/projects/uv/Camera Grid
- Excludes the built application bundle from the file list

## Concepts
- git file tracking
- project structure

## Files
- `.gitignore`
- `AGENTS.md`
- `Camera Grid.code-workspace`
- `IDEA.md`
- `design/Caution 6X4.png`
- `design/Caution.png`
- `design/danger.png`
- `design/danger_copy_for_test.png`
- `notes/brief.md`
- `scripts/CameraGrid.spec`
- `scripts/lens_optics.py`
- `scripts/mask_calculator.py`
- `scripts/perforated_mask.py`
- `scripts/perforated_mask_app.py`
- `test-measure.json`
- `test_perforated_mask.py`

_Importance: 2 · Confidence: 1_
