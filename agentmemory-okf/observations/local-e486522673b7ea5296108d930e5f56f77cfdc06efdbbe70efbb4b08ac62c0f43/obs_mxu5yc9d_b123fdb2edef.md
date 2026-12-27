---
type: file_edit
title: Patched agentmemory-reorg-recovery skill with data migration pitfalls
description: skill_manage patch added multi-section pitfalls to agentmemory-reorg-recovery
resource: agentmemory://observation/obs_mxu5yc9d_b123fdb2edef
tags: ["AM data directory migration", "AGENTMEMORY_DATA_DIR", "mem%3A<scope>.bin store format", "engine-state.json", "skill patch", "zsh glob #", "file_edit"]
timestamp: 2026-12-19T08:36:52.753312+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A skill_manage patch operation added detailed pitfalls documentation to the agentmemory-reorg-recovery skill. The new content covers the three locations where the AM data directory path is configured, the binary trailer format of store files, rsync ownership requirements, and zsh globbing restrictions on # characters. This matters because moving AM's data directory incorrectly can corrupt index state or break service startup.

## Facts
- Tool: skill_manage, action: patch, name: agentmemory-reorg-recovery, success: true
- AM data path is baked into three places: EnvironmentFile AGENTMEMORY_DATA_DIR, data/compose/worker-compose.yaml, and ~/.agentmemory/engine-state.json
- Store is a directory of mem%3A<scope>.bin files containing JSON plus an 8-byte binary trailer (sequence number)
- rsync --delete into a store directory requires chown -R davec:davec on the target first to avoid Permission denied
- zsh treats # as a glob; inline comments must be avoided in pasted blocks
- Task ID: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43

## Concepts
- AM data directory migration
- AGENTMEMORY_DATA_DIR
- mem%3A<scope>.bin store format
- engine-state.json
- skill patch
- zsh glob #

## Files
- `agentmemory-reorg-recovery`

_Importance: 5 · Confidence: 1_
