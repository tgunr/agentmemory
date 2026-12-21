---
type: file_edit
title: Update tq-serve-debug skill metadata and trigger section
description: Expanded SKILL.md frontmatter and restructured usage documentation
resource: agentmemory://observation/obs_mtbdvokg_34bbfc7b8219
tags: ["skill documentation", "frontmatter metadata", "TurboQuant-MLX debugging", "hermes skill format", "file_edit"]
timestamp: 2026-08-27T10:32:18.971860+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

The patch expanded the tq-serve-debug skill by adding structured frontmatter metadata (version, author, license, hermes tags) and splitting usage conditions into a "When to Use" section with a separate "Trigger" subsection. This improves skill discoverability and clarifies when to load the debugging skill for TurboQuant-MLX local server hangs or 500 errors.

## Facts
- Modified /Users/davec/.hermes/skills/mlops/tq-serve-debug/SKILL.md via patch
- Added version: 1, author: davec, license: MIT to YAML frontmatter
- Added hermes metadata block with tags [turboquant, mlx, local-model, debugging, macos] and related_skills [turboquant-mlx-run, hermes-config-audit]
- Renamed "Trigger" section to "When to Use" and added new "Trigger" subsection referencing "When to Use"
- Server is turboquant_mlx.serve (or serve_vlm for 27B) launched via tq_switch.sh, bound on :8000

## Concepts
- skill documentation
- frontmatter metadata
- TurboQuant-MLX debugging
- hermes skill format

## Files
- `/Users/davec/.hermes/skills/mlops/tq-serve-debug/SKILL.md`

_Importance: 4 · Confidence: 1_
