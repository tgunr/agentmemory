---
type: subagent
title: hermes-multi-machine-sync skill viewed
description: skill_view returned multi-machine Hermes state sync documentation
resource: agentmemory://observation/obs_mxiwehrh_55c767ce94e7
tags: ["hermes multi-machine sync", "layer topology", "state synchronization", "config layering", "subagent"]
timestamp: 2026-12-11T11:24:02.285757+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A skill_view call retrieved the hermes-multi-machine-sync skill documentation. It defines a layered topology for syncing Hermes state across machines without mirroring ~/.hermes wholesale, separating shared read-mostly layers from machine-local state, with filesystem-based sync over a network mount and a bare git repo for history safety.

## Facts
- Skill name: hermes-multi-machine-sync; description: "Use when syncing Hermes state across multiple machines."
- Layer topology: Skills (shared read-mostly via skills.external_dirs; local shadows external on collision), Slash commands (shared via repo, 18 commands with portable paths in config/quick-commands.yaml), Identity USER.md (one-way replica rsync from hub), Memory MEMORY.md (machine-local, never merged), MCP (portable base only; never mirror OS-bound servers to Linux), Secrets .env (manual one-way, never in git or agent-synced), Sessions (machine-local, export bundles only), Config (portable base + per-machine overlay)
- Sync mechanics: filesystem is the sync; one host owns the share, consumers auto-mount; no pull crons or rsync loops; bare git repo at share root for history/conflict safety; commits from hub over mount
- Update procedure: git fetch origin; measure behind/ahead; stash dirty tree with label (git stash push -u -m); fast-forward if behind-only; rebase or abort and preserve branch if diverged; run hermes update --yes or --no-gateway-restart then bounce deliberately
- Version wire: old client against new backend returns client_upgrade_required on session mutation; new backend against old client quietly drops payload fields; viewer app and runtime checkout must be updated together

## Concepts
- hermes multi-machine sync
- layer topology
- state synchronization
- config layering

## Files
- `~/.hermes/skills`
- `config/quick-commands.yaml`
- `USER.md`
- `MEMORY.md`
- `.env`

_Importance: 5 · Confidence: 1_
