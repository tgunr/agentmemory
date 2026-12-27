---
type: file_write
title: Created hermes-multi-machine-sync skill and sync-layers.md reference
description: skill_manage tool applied two operations: skill creation and reference file write
resource: agentmemory://observation/obs_mu75ax4w_4a1d3c0b777b
tags: ["multi-machine state synchronization", "layer-based sync topology", "Hermes configuration management", "skill shadowing and external_dirs", "file_write"]
timestamp: 2026-09-18T16:00:51.004155+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 6
confidence: 1
---
# Summary

The skill_manage tool created the hermes-multi-machine-sync skill and wrote the references/sync-layers.md reference file. The skill defines a layer-based synchronization strategy for Hermes state across multiple machines, emphasizing that ~/.hermes should never be mirrored wholesale. Instead, each layer (skills, identity, memory, MCP, secrets, sessions, config) gets a specific topology and mechanism to avoid clobbering machine-specific state and write races.

## Facts
- Skill "hermes-multi-machine-sync" created describing multi-machine Hermes state synchronization by layer
- File "references/sync-layers.md" written with per-layer rationale and edge cases
- Both operations succeeded: operations_applied = 2
- Sync topology: skills shared read-mostly via external_dirs with local shadowing; identity one-way replica hub→consumers; memory machine-local; MCP portable base only; secrets manual one-way; sessions machine-local; config base + overlay
- Filesystem-is-the-sync model: one host owns the share, consumers auto-mount, bare git repo at share root for history
- Pitfalls documented: connect by literal IP, SMB last-write-wins race risks, keychain/launchd GUI-context requirements for mounts

## Concepts
- multi-machine state synchronization
- layer-based sync topology
- Hermes configuration management
- skill shadowing and external_dirs

## Files
- `references/sync-layers.md`

_Importance: 6 · Confidence: 1_
