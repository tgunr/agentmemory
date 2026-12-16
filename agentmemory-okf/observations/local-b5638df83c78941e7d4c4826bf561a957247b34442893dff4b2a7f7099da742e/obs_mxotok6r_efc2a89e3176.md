---
type: CommandRun
title: Compare Git references between directories
description: Differential analysis of Git refs in am-scrub
resource: agentmemory://observation/obs_mxotok6r_efc2a89e3176
tags: ["git for-each-ref", "git ref comparison", "git metadata", "commandrun"]
timestamp: 2026-12-15T14:54:30.195264+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 4
confidence: 1
---
# Summary

The command compares Git references between the current repository in /tmp/am-scrub/agentmemory and a backup in /tmp/am-scrub/oldgit-check. It identifies a slight reduction in the number of references available in the new state.

## Facts
- Old refs count: 86
- New refs count: 83
- Total refs processed: 169
- Example refs include: heads/kilo, local, main, feat/kilo-connect-adapter, kilo-integrate

## Concepts
- git for-each-ref
- git ref comparison
- git metadata

## Files
- `/tmp/am-scrub/agentmemory`
- `/tmp/am-old-refs.txt`
- `/tmp/am-new-refs.txt`

_Importance: 4 · Confidence: 1_
