---
type: Observation
title: Hermes multi-machine sync skill documentation viewed
description: skill_view for hermes-multi-machine-sync
resource: agentmemory://observation/obs_mu765kvy_67f08aea529b
tags: ["Hermes sync", "multi-machine sync", "layer-based topology", "external_dirs", "bare git repo", "launchd GUI context", "observation"]
timestamp: 2026-09-18T16:24:41.468375+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 6
confidence: 1
---
# Summary

The agent viewed the hermes-multi-machine-sync skill documentation, which defines a layer-based synchronization strategy for Hermes state across multiple machines. The skill specifies per-layer topology rules (shared read-mostly, one-way replica, machine-local) and warns against wholesale mirroring of ~/.hermes, while detailing repo mechanics, mount verification, and SSH/keychain pitfalls. This matters because it establishes the canonical approach for keeping Hermes consistent across machines without clobbering machine-specific state.

## Facts
- Skill name: hermes-multi-machine-sync
- Skill path: hermes-multi-machine-sync/SKILL.md
- Skill dir: /Users/davec/.hermes/skills/hermes-multi-machine-sync
- Sync strategy: layer-based topology, never mirror ~/.hermes wholesale
- Layers: Skills (shared read-mostly via external_dirs), Identity (one-way replica via rsync), Memory (machine-local), MCP (portable base only), Secrets (manual one-way), Sessions (machine-local via export bundles), Config (base + overlay)
- Repo mechanics: filesystem IS the sync, bare git repo at share root for history, SMB mount, consumers auto-mount
- Pitfalls: use literal IP for connections, keychain reads require launchd GUI context, verify mounts via mount | grep smbfs, use non-login shell with explicit PATH for hermes over SSH

## Concepts
- Hermes sync
- multi-machine sync
- layer-based topology
- external_dirs
- bare git repo
- launchd GUI context

## Files
- `hermes-multi-machine-sync/SKILL.md`
- `/Users/davec/.hermes/skills/hermes-multi-machine-sync`

_Importance: 6 · Confidence: 1_
