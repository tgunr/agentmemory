---
type: discovery
title: print.html data model has no "craft"/"crafts" field
description: Search in /tmp/atomm/print.html for craft-related keys
resource: agentmemory://observation/obs_mxkvxp75_c76b17659b5c
tags: ["data model discovery", "Atomm project serialization", "discovery"]
timestamp: 2026-12-12T20:46:31.121653+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

Inspected the serialized Atomm project data in print.html to find how project types/crafts are represented. No "craft" or "crafts" key exists; the only "type" usages are generic per-entity type references (type:63, type:117), so craft classification must come from elsewhere or is absent in this dump.

## Facts
- File searched: /tmp/atomm/print.html
- Occurrences of "crafts": 0
- Occurrences of "craft": 0
- Occurrences of "types": 0
- Occurrences of "type": 121, used as generic field (e.g. type:63, type:117) not craft classification
- Project data is a normalized/indexed JSON-like structure (numeric value refs, e.g. "1\/8\"(3mm) Basswood Plywood")

## Concepts
- data model discovery
- Atomm project serialization

## Files
- `/tmp/atomm/print.html`

_Importance: 5 · Confidence: 1_
