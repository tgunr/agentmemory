---
type: discovery
title: Skill Discovery: hermes-multi-machine-sync
description: Architectural guidelines for multi-machine Hermes synchronization
resource: agentmemory://observation/obs_mvwzh07k_e6e8281a35d3
tags: ["multi-machine synchronization", "layer-based sync", "MCP server portability", "machine-local vs shared state", "bare git repo sync", "discovery"]
timestamp: 2026-10-31T22:39:20.137852+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 9
confidence: 1
---
# Summary

The agent retrieved the 'hermes-multi-machine-sync' skill documentation. This provides the critical architectural blueprint for how to synchronize state across multiple machines without clobbering machine-specific data like memory, sessions, or OS-bound MCP servers.

## Facts
- Synchronization must be done by LAYER, not by mirroring ~/.hermes wholesale.
- Skills: Local copies with external_dirs pointing to shared network repo.
- Slash commands: Shared via repo using portable paths in config/quick-commands.yaml.
- Identity (USER.md): One-way replica via rsync from authorship hub.
- Memory (MEMORY.md): Strictly machine-local; cross-machine facts belong in USER.md.
- MCP: Share generic servers, but never OS-bound servers (e.g., apple-mcp) across different OS types.
- Secrets (.env): Manual one-way transfer only; never synced.
- Sessions: Machine-local; use export bundles for transfer.
- Filesystem sync: One host owns the share, consumers auto-mount; uses a bare git repo at share root for safety.
- Warning: Avoid using bash -lc over SSH as login-shell banners can swallow CLI output.

## Concepts
- multi-machine synchronization
- layer-based sync
- MCP server portability
- machine-local vs shared state
- bare git repo sync

## Files
- `hermes-multi-machine-sync/SKILL.md`
- `references/sync-layers.md`
- `references/slash-command-sync.md`

_Importance: 9 · Confidence: 1_
