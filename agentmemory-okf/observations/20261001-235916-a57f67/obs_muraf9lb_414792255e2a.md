---
type: file_edit
title: Patched token_audit.py to track dump reasons
description: Skill hermes-config-audit, scripts/token_audit.py
resource: agentmemory://observation/obs_muraf9lb_414792255e2a
tags: ["token audit", "request dump classification", "preflight vs failure regimes", "file_edit"]
timestamp: 2026-10-02T18:19:35.371633+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

The token audit script was updated to classify captured request dumps by their recorded reason and report the distribution. It now also warns when a mix of preflight and failure dumps is present, since that indicates the averaged data spans multiple regimes rather than one consistent scenario.

## Facts
- Two patches applied successfully to scripts/token_audit.py in skill hermes-config-audit
- First patch added a reasons Counter capturing doc.get("reason", "?") per dump, and restructured loading to retain the full doc for reason extraction
- Second patch expanded the summary output to print dump reasons dict and warn when preflight dumps are fewer than total used dumps

## Concepts
- token audit
- request dump classification
- preflight vs failure regimes

## Files
- `scripts/token_audit.py`

_Importance: 5 · Confidence: 1_
