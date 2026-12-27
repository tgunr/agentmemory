---
type: CommandRun
title: Inspect /Volumes/AI storage layout and sizes
description: Terminal listing of models volume contents and disk usage
resource: agentmemory://observation/obs_mtol2wve_c0a1d6b6282f
tags: ["disk usage inspection", "model storage layout", "commandrun"]
timestamp: 2026-09-05T16:14:53.915102+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 2
confidence: 1
---
# Summary

Listed the contents and total sizes of model directories on /Volumes/AI to understand storage layout. The models directory holds 40G including modelfiles and templates, while hf-diffusion-models holds 5.1G. diskutil metadata was unavailable, but stat confirmed the mount path type.

## Facts
- /Volumes/AI/models/ contains: macmlx, ModelTemplate, ModelTests, sara.modelfile, sarah.json, sarah.modelfile, templates
- /Volumes/AI/hf-diffusion-models size: 5.1G
- /Volumes/AI/models size: 40G
- diskutil info returned no matching volume metadata lines
- stat reports /Volumes/AI filesystem type as /

## Concepts
- disk usage inspection
- model storage layout

## Files
- `/Volumes/AI/models`
- `/Volumes/AI/hf-diffusion-models`

_Importance: 2 · Confidence: 1_
