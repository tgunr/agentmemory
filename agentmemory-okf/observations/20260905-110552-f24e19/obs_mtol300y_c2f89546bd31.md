---
type: CommandRun
title: Inspect /Volumes/AI mount contents and capacity
description: SMB share listing and disk usage check
resource: agentmemory://observation/obs_mtol300y_c2f89546bd31
tags: ["SMB mount", "disk usage", "AI workspace volume", "commandrun"]
timestamp: 2026-09-05T16:14:58.014482+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 2
confidence: 1
---
# Summary

The command listed the contents of the /Volumes/AI SMB share and checked its disk usage. The volume is a 1.2Ti SAMBA share at roughly 48% capacity, holding AI tooling, models, data, prompts, and agent memory directories. A zero-byte stray file with a SQL-like name sits at the root and may warrant cleanup.

## Facts
- Path /Volumes/AI (case-insensitive on macOS) resolves to SMB mount //davec@SAMBA/ai mounted at /Volumes/ai
- Filesystem capacity: 1.2Ti total, 575Gi used, 627Gi available, 48% used (602M inodes used)
- Top-level directories include: agentmemory, agentmemory-hooks, ai, archive, cache, Comfy, data, diffusionbee, hf-diffusion-models, kilocode, LMStudio, models, ollama, prompts, Servers, src, tools
- Hidden/config entries include .obsidian, .diffusionbee, .DocumentRevisions-V100, .fseventsd, .Spotlight-V100
- AGENTS.md present at volume root (6338 bytes, dated Aug 11)
- Stray file named "SELECT timestamp, level, message FROM logs ORDER BY timestamp DESC LIMIT 20;" exists at root (0 bytes)
- mount | grep AI returned no output (mount name uses lowercase "ai")

## Concepts
- SMB mount
- disk usage
- AI workspace volume

## Files
- `/Volumes/AI/AGENTS.md`

_Importance: 2 · Confidence: 1_
