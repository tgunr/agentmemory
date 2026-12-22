---
type: file_edit
title: pve-post-boot-check Gotchas section expanded
description: skill_manage patch to pve-post-boot-check documentation
resource: agentmemory://observation/obs_mw50z26b_6069ad5eec7d
tags: ["pve-post-boot-check", "cold start endpoint retry", "Proxmox VE post-boot verification", "file_edit"]
timestamp: 2026-11-06T13:43:31.518854+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

Patched the pve-post-boot-check skill's Gotchas section to document cold-start endpoint failures in the first ~5 minutes after boot, including qdrant collection replay before binding :6333, docmost/kb database waits, and the script's ~70s retry behavior. Also added context that Supermicro boot took ~6.5 minutes due to slow POST and ZFS import scan. The patch was applied successfully.

## Facts
- Skill name: pve-post-boot-check
- Action: patch
- old_string: 2-bullet Gotchas section
- new_string: 4-bullet Gotchas section added Qdrant cold start (~2 min with 56 collections, binds :6333), docmost/kb database waits, ~70s endpoint retry behavior, Supermicro boot ~6.5 min context
- Output: success=true, 1 operation applied

## Concepts
- pve-post-boot-check
- cold start endpoint retry
- Proxmox VE post-boot verification

## Files
- `pve-post-boot-check`

_Importance: 5 · Confidence: 1_
