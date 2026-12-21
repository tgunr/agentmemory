---
type: Search
title: Session search for turboquant-mlx qwen3 model and filament sourcing
description: Query across sessions for tq14/tq27/tq08/turboquant-mlx model tokens returned a filament-sourcing session using qwen3-14b-tq4
resource: agentmemory://observation/obs_mtait84s_3edaece851b5
tags: ["turboquant-mlx", "qwen3-14b-tq4", "model provider switching", "3D printing filament sourcing", "polypropylene PP filament", "session search", "search"]
timestamp: 2026-08-26T20:02:36.265678+00:00
source: agentmemory
session_id: 20260826_150154_1f78d2
importance: 3
confidence: 1
---
# Summary

A session search for turboquant quantization model tokens surfaced a prior TUI session that had switched to the qwen3-14b-tq4 model through the turboquant provider. That session was actually discussing polypropylene filament sourcing with vendor URLs and prices, which is unrelated to the model tokens but reveals the active model routing.

## Facts
- Search query was "tq14 OR tq27 OR tq08 OR tq-stop OR turboquant-mlx OR qwen3-14b-tq4 OR qwen3-27b" with limit 50, newest first, mode discover.
- Top result session id 20260826_102819_215d61, source tui, titled "Non Sticky 3D Filament", last active August 26, 2026 at 10:28 AM.
- The session's active model is /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 via provider turboquant, per a system message at message id 85714.
- User asked to locate real sources and costs for polypropylene 3D printing filament; assistant listed FormFutura Centaur PP at €28.92 for 500 g, Inslogic PP food-contact safe at $47.99 for 0.8 kg, Amazon YOUSU/Reprapper spools around $25-35/kg, Prusament PP roughly $35-55/kg, 3DXTECH PP, and BASF Ultrafuse PP.
- Assistant cited URLs including formfutura.com/centaur-pp, store.inslogic3d.com/products/pp-filament, 3dxtech.com/collections/polypropylene-pp, and Amazon listing B09QQGG6SY.

## Concepts
- turboquant-mlx
- qwen3-14b-tq4
- model provider switching
- 3D printing filament sourcing
- polypropylene PP filament
- session search

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 3 · Confidence: 1_
