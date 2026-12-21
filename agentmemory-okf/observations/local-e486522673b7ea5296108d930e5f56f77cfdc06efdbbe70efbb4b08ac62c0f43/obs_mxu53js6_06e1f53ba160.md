---
type: CommandRun
title: Compared agent memory key stores across /alpha and live mounts
description: Ran findmnt and Python key-set comparison across three state_store.db directories
resource: agentmemory://observation/obs_mxu53js6_06e1f53ba160
tags: ["ZFS filesystem mount options", "agentmemory state_store key comparison", "stato bin key set synchronization", "commandrun"]
timestamp: 2026-12-19T08:12:56.166494+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command compared .bin key sets across live, alpha, and mac-stub agentmemory state stores. It revealed that the alpha mount holds only 31 keys versus 10743 in live, with 10728 keys absent from alpha, indicating the alpha replica is far out of sync. Mount output showed /alpha and /alpha/data are separate ZFS filesystems with differing case-sensitivity options.

## Facts
- /alpha mounted as zfs with options rw,noatime,xattr,posixacl,casesensitive
- /alpha/data mounted as zfs with options rw,noatime,xattr,posixacl,caseinsensitive
- live store (/opt/mcp/agentmemory/data/state_store.db): 10743 keys, 424.4 MB
- alpha store (/alpha/data/agentmemory/state_store.db): 31 keys, 0.5 MB
- mac-stub store (/Users/davec/data/agentmemory/data/state_store.db): 3 keys, 0.0 MB
- live - alpha difference: 10728 keys missing from alpha; alpha - live: 16 keys
- mac-stub is a strict subset of both live (missing 10740) and alpha (missing 28)
- Command exit code 0, no error; auto-approved via saved 'always' approval after heredoc script flag

## Concepts
- ZFS filesystem mount options
- agentmemory state_store key comparison
- stato bin key set synchronization

## Files
- `/opt/mcp/agentmemory/data/state_store.db`
- `/alpha/data/agentmemory/state_store.db`
- `/Users/davec/data/agentmemory/data/state_store.db`

_Importance: 5 · Confidence: 1_
