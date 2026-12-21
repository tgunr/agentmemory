---
type: CommandRun
title: Compare UI IDs between old and new JS bundles
description: Terminal Python regex extraction of id-like keys from two frontend bundles
resource: agentmemory://observation/obs_mvuh8h4t_a20b3890a582
tags: ["JS bundle diff", "regex extraction", "asset hash index-CDL2U5rU", "UI IDs", "commandrun"]
timestamp: 2026-10-30T04:33:16.729628+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 4
confidence: 1
---
# Summary

A terminal script compared identifier-like strings extracted from two JS bundles to spot differences between builds. The result shows renamed, removed, and added UI IDs that may indicate translation keys or command mappings needing review.

## Facts
- Script read /tmp/pro-index.js and /tmp/asar-mini/dist/assets/index-CDL2U5rU.js and extracted id values matching id: '...'/'...' with a regex.
- Old bundle /tmp/pro-index.js yielded 162 unique IDs; new bundle /tmp/asar-mini/dist/assets/index-CDL2U5rU.js yielded 152 unique IDs.
- New bundle contains change-workspace-path, generate, and history which were absent from the old bundle.
- Old bundle contains copy-workspace-path, archived, and focus which are absent from the new bundle.

## Concepts
- JS bundle diff
- regex extraction
- asset hash index-CDL2U5rU
- UI IDs

## Files
- `/tmp/pro-index.js`
- `/tmp/asar-mini/dist/assets/index-CDL2U5rU.js`

_Importance: 4 · Confidence: 1_
