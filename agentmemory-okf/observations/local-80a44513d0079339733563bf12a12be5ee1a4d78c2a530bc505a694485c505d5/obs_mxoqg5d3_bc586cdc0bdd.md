---
type: Observation
title: Data analysis script for design inventory audit
description: Python script analyzing design sweeps against verification data
resource: agentmemory://observation/obs_mxoqg5d3_bc586cdc0bdd
tags: ["automated design audit", "data validation", "image property analysis", "luminosity analysis", "observation"]
timestamp: 2026-12-15T13:23:58.887178+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 5
confidence: 1
---
# Summary

The user provided a Python script designed to perform a complex audit of design assets. It correlates design JSON files with verification results to detect visual anomalies in automated design sweeps.

## Facts
- Script compares design sweeps (JSON files) with verification records and raw inventory data.
- Identifies design failures based on white pixel share, gold pixel share, visibility, and luminosity (artMed/groundMed).
- Flags issues such as "not recoloured", "invisible at display size", "structure not preserved", and "ground not black".
- Filters for specific width (1440) and excludes certain sweep types (verify, interactive, focus, final, contrast).
- Assigns severity levels (low, medium, high) based on failure type.

## Concepts
- automated design audit
- data validation
- image property analysis
- luminosity analysis

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71`
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/audit/inventory_raw.json`

_Importance: 5 · Confidence: 1_
