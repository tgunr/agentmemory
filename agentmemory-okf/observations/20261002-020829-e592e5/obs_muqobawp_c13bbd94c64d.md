---
type: CommandRun
title: Verified memories and backup coverage for retiring Hermes profiles
description: post_tool_call hook, terminal command executed
resource: agentmemory://observation/obs_muqobawp_c13bbd94c64d
tags: ["backup verification", "profile consolidation", "Hermes memory system", "tarball integrity check", "commandrun"]
timestamp: 2026-10-02T08:00:38.902567+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

Verified that memory files exist across the three retiring Hermes profiles (personal, shop, ranch) and confirmed the preconsolidation backup tarball fully covers those profile directories, including auth.json and memory files. This matters as a safety check before profile consolidation work.

## Facts
- Command ran in ~/.hermes, checking profiles/personal, profiles/shop, profiles/ranch memories directories
- personal profile contains: MEMORY.md.lock, MEMORY.md
- shop profile contains: MEMORY.md.lock, MEMORY.md, USER.md.lock, USER.md
- ranch profile contains: MEMORY.md, USER.md
- Backup tar exists at ~/.hermes_backups/preconsolidation_20261002_022958/sessions_personal_shop_ranch.tgz (53,747,457 bytes)
- Tar covers 3031 files under personal/, shop/, ranch/ directories
- Tar includes auth.json and memories contents for personal and shop profiles
- Exit code 0, no errors

## Concepts
- backup verification
- profile consolidation
- Hermes memory system
- tarball integrity check

## Files
- `/Users/davec/.hermes_backups/preconsolidation_20261002_022958/sessions_personal_shop_ranch.tgz`
- `~/.hermes/profiles/personal/memories/`
- `~/.hermes/profiles/shop/memories/`
- `~/.hermes/profiles/ranch/memories/`

_Importance: 5 · Confidence: 1_
