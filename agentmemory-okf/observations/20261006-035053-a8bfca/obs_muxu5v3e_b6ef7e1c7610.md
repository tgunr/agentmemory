---
type: discovery
title: Inspect Kilo Code VSCode Extension Storage
description: Exploring storage directories for Kilo Desktop and VSCode extension
resource: agentmemory://observation/obs_muxu5v3e_b6ef7e1c7610
tags: ["VSCode extension storage", "index caching", "globalStorage", "discovery"]
timestamp: 2026-10-07T08:18:46.057312+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 3
confidence: 1
---
# Summary

The user executed a command to list and inspect the storage directories for both Kilo Desktop and the Kilo Code VSCode extension. This reveals a large number of JSON index cache files, which is important for understanding how the extension manages its state and indexing.

## Facts
- Kilo Code VSCode extension uses globalStorage at ~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code
- Storage contains numerous "roo-index-cache-[hash].json" files
- Directories 'cache' and 'puppeteer' exist within the VSCode extension storage

## Concepts
- VSCode extension storage
- index caching
- globalStorage

## Files
- `~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code`
- `~/Library/Application Support/Kilo Desktop/storage`

_Importance: 3 · Confidence: 1_
