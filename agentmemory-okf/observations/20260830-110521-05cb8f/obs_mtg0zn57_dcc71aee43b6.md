---
type: CommandRun
title: Diff of two agentmemory summary files shows only permalink differs
description: Comparison of two summary files in ~/.startup/basic-memory/summary/agentmemory
resource: agentmemory://observation/obs_mtg0zn57_dcc71aee43b6
tags: ["diff comparison", "agentmemory summary files", "permalink deduplication", "commandrun"]
timestamp: 2026-08-30T16:30:19.623469+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 2
confidence: 1
---
# Summary

A terminal diff was run to check whether two agentmemory summary files were duplicates or twins. The only discrepancy is the permalink on line 17, so the two entries are content-identical apart from their URL identifiers. This suggests one may be a duplicate or renamed copy of the other.

## Facts
- Compared 20260613_090729_23008600.md with web-search-for-slow-roasted-duck-recipes-with-cooking-techni.md in ~/.startup/basic-memory/summary/agentmemory
- Only one line differs: line 17, the permalink value
- First file permalink is main/summary/agentmemory/20260613-090729-23008600
- Second file permalink is main/summary/agentmemory/web-search-for-slow-roasted-duck-recipes-with-cooking-techni
- Diff exit code was 0, meaning the files otherwise have identical content

## Concepts
- diff comparison
- agentmemory summary files
- permalink deduplication

## Files
- `~/.startup/basic-memory/summary/agentmemory/20260613_090729_23008600.md`
- `~/.startup/basic-memory/summary/agentmemory/web-search-for-slow-roasted-duck-recipes-with-cooking-techni.md`

_Importance: 2 · Confidence: 1_
