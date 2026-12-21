---
type: CommandRun
title: Verified basic-memory sentinel and relation state after cleanup
description: post_tool_call hook checking whether watcher re-polluted indexes
resource: agentmemory://observation/obs_mtg2tizf_c3ed2b39d2ba
tags: ["basic-memory sentinel", "bm-graph-links", "relation index", "markdown graph links", "commandrun"]
timestamp: 2026-08-30T17:21:33.529276+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to verify the current state of the basic-memory system: counted files with the bm-graph-links sentinel, queried the relation count in memory.db, and inspected the tail of API Keys and Tokens Index.md. The results show 61 sentinel-bearing files, 8 database relations, and a properly bounded bm-graph-links block in the sample file, indicating the index state after cleanup.

## Facts
- 61 markdown files under /Users/davec/.startup/basic-memory contain the bm-graph-links:start sentinel
- The SQLite database at /Users/davec/.basic-memory/memory.db contains 8 rows in the relation table
- API Keys and Tokens Index.md has 2 occurrences of bm-graph-links (start and end sentinels)
- The sample index file shows relation entries with empty bold relation markers (relation: **)

## Concepts
- basic-memory sentinel
- bm-graph-links
- relation index
- markdown graph links

## Files
- `/Users/davec/.startup/basic-memory/config/keys/API Keys and Tokens Index.md`
- `/Users/davec/.basic-memory/memory.db`

_Importance: 5 · Confidence: 1_
