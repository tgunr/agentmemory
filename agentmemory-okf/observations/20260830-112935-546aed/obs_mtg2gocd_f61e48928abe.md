---
type: CommandRun
title: Database relation cleanup retaining 8 records
description: Cleaned /Users/davec/.basic-memory/memory.db, deleting 794 of 802 relations
resource: agentmemory://observation/obs_mtg2gocd_f61e48928abe
tags: ["SQLite database cleanup", "relation pruning", "データベース関係クリーンアップ", "commandrun"]
timestamp: 2026-08-30T17:11:33.937933+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

A terminal command backed up the basic-memory SQLite database and then deleted 794 of 802 relations, keeping only 8 that reference API tokens/secrets or specific link patterns. This appears to be a data pruning operation to retain only essential credential-related relations in the memory store.

## Facts
- Backed up memory.db to /tmp/bm_memory_before_cleanup.db before cleanup
- Deleted 794 relations, kept 8 matching token/API key relations or specific link types
- Remaining relations involve API tokens: GitHub Tokens, BitBucket API Token, AI Services API Keys, Google Services API Keys, Cloudflare API Tokens, Discord Bot Token
- Two remaining links_to relations: 'memory:MEMORY_ID' and '\"$(basename \"$link\")\" != *.*'
- Command exited with code 0, no errors

## Concepts
- SQLite database cleanup
- relation pruning
- データベース関係クリーンアップ

## Files
- `/Users/davec/.basic-memory/memory.db`
- `/tmp/bm_memory_before_cleanup.db`

_Importance: 5 · Confidence: 1_
