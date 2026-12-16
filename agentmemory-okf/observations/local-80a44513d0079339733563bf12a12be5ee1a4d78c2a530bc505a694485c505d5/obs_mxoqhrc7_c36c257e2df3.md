---
type: CommandRun
title: Generate and inspect QA report
description: Executing build_report.py to audit gold-on-black rendering
resource: agentmemory://observation/obs_mxoqhrc7_c36c257e2df3
tags: ["QA reporting", "gold-on-black rendering", "luminance mapping", "asset auditing", "commandrun"]
timestamp: 2026-12-15T13:25:14.023637+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 5
confidence: 1
---
# Summary

The agent executed a reporting script to audit the gold-on-black rendering on the production site. The resulting report identifies specific asset-based rendering failures where source luminance levels cause incorrect mapping to gold or black.

## Facts
- Ran `build_report.py` which generated a 3903-line `qa-report.md`.
- QA Verdict: 238/242 cards pass; 4 cards fail across 3 source assets.
- Failure 1 (High): MonsteryPodkladki (dxf) results in an empty black box because 100% white source maps to black.
- Failure 2 (Medium): Flow (png) results in 99.7% gold frame due to ground mapping issues with grey gradients.
- Failure 3 (Medium): Layered (png) results in 100% gold frame due to high ground values.
- Python SyntaxWarnings detected in `build_report.py` regarding invalid escape sequences in strings.

## Concepts
- QA reporting
- gold-on-black rendering
- luminance mapping
- asset auditing

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/build_report.py`
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/qa-report.md`

_Importance: 5 · Confidence: 1_
