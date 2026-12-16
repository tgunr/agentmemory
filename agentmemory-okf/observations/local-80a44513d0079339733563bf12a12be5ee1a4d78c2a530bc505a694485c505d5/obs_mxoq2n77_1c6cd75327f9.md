---
type: CommandRun
title: Run automated visual verification script
description: Executing browser-based validation across multiple design categories
resource: agentmemory://observation/obs_mxoq2n77_1c6cd75327f9
tags: ["automated visual verification", "browser automation", "data validation", "design metrics", "commandrun"]
timestamp: 2026-12-15T13:13:28.819027+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 5
confidence: 1
---
# Summary

A custom Python script was executed via browser_exec to perform source-aware verification of design cards at 1440px viewport width. The script identifies visual or metadata anomalies based on specific thresholds for grounding and art metrics, providing a summary of flags per category.

## Facts
- Script iterates through 8 categories: Flow, Geometric, Layered, Mirrored, MonsteryPodkladki, Ornate, Square, Tree_Art.
- Verification criteria include groundMed > 12, artMed < 40, correlation (corr) < 0.2, or missing artN.
- Results are saved to verify-{slug}.json files.
- Execution detected issues in categories like Tree_Art (11 flags) and MonsteryPodkladki (1 flag).

## Concepts
- automated visual verification
- browser automation
- data validation
- design metrics

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/boot.py`

_Importance: 5 · Confidence: 1_
