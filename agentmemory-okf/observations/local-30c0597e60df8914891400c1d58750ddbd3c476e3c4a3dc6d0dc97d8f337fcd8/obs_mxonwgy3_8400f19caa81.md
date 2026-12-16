---
type: CommandRun
title: Analyze browser render audit data
description: Summarizing rendered asset types across various categories
resource: agentmemory://observation/obs_mxonwgy3_8400f19caa81
tags: ["browser rendering audit", "canvas-gold", "data visualization", "MonsteryPodkladki", "commandrun"]
timestamp: 2026-12-15T12:12:41.547620+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 3
confidence: 1
---
# Summary

Ran a Python script to parse browser rendering audit logs. The script counts the distribution of rendering methods ('canvas-gold' vs 'original') for different art categories.

## Facts
- Processed '../audit/browser_render.json'
- Tree_Art has the largest sample size (108 rows)
- Predominant rendering mode is 'canvas-gold' across most categories
- Some categories like 'Flow', 'Mirrored', and 'Baroque' contain 'original' rendering types

## Concepts
- browser rendering audit
- canvas-gold
- data visualization
- MonsteryPodkladki

## Files
- `../audit/browser_render.json`

_Importance: 3 · Confidence: 1_
