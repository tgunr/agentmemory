---
type: CommandRun
title: Verified wikilink placement inside sentinel block in token index note
description: execute_code parsed API Keys and Tokens Index.md for [[...]] links inside vs outside bm-graph-links sentinels
resource: agentmemory://observation/obs_mtg2y4mi_ed17a43fdb2e
tags: ["[[wikilinks]]", "sentinel block markers", "graph link extraction", "commandrun"]
timestamp: 2026-08-30T17:25:08.198359+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 3
confidence: 1
---
# Summary

A Python script scanned the token index note for [[...]] wikilinks separated by bm-graph-links sentinel markers. It confirmed all six key/token links appear inside the sentinel block with config/keys/ path prefixes, while the same links appear outside without prefixes. This verifies where [[GitHub Tokens]] resides relative to the sentinel.

## Facts
- File read: /Users/davec/.startup/basic-memory/config/keys/API Keys and Tokens Index.md
- Sentinel markers: bm-graph-links:start and bm-graph-links:end
- Inside sentinel links include config/keys/ path prefix (e.g., config/keys/GitHub Tokens)
- Outside sentinel links omit path prefix (e.g., GitHub Tokens)
- [[GitHub Tokens]] is inside the sentinel block

## Concepts
- [[wikilinks]]
- sentinel block markers
- graph link extraction

## Files
- `/Users/davec/.startup/basic-memory/config/keys/API Keys and Tokens Index.md`

_Importance: 3 · Confidence: 1_
