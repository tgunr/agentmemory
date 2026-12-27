---
type: FileRead
title: Read Obsidian vault configuration
description: Lists registered Obsidian vaults and open state
resource: agentmemory://observation/obs_mtg1o0rf_c417881fff69
tags: ["Obsidian configuration", "vault registry", "fileread"]
timestamp: 2026-08-30T16:49:17.015028+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 2
confidence: 1
---
# Summary

Read Obsidian's global config to enumerate registered vaults and which are currently open. Three of four vaults are open; basic-memory is registered but not marked open.

## Facts
- File: /Users/davec/Library/Application Support/obsidian/obsidian.json
- Four vaults registered: basic-memory (/Users/davec/basic-memory), AI (/Users/davec/Documents/Obsidian/AI), Main (/Users/davec/Documents/Obsidian/Main), Obsidian Sandbox (/Users/davec/Library/Application Support/obsidian/Obsidian Sandbox)
- Open vaults: AI, Main, Obsidian Sandbox (basic-memory not marked open)

## Concepts
- Obsidian configuration
- vault registry

## Files
- `/Users/davec/Library/Application Support/obsidian/obsidian.json`

_Importance: 2 · Confidence: 1_
