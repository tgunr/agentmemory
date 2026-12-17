---
type: CommandRun
title: Explore hermes profile management CLI
description: Inspecting help documentation for profile creation and deletion
resource: agentmemory://observation/obs_muqnjfd2_57513c14d92a
tags: ["CLI profile management", "profile cloning", "import-agent sync manifest", "hermes profile", "commandrun"]
timestamp: 2026-10-02T07:38:58.308284+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

The user executed help commands for the hermes CLI profile management tools. This reveals the capability to clone profiles with varying levels of state and connectivity, including synchronization of import agents.

## Facts
- hermes profile create supports --clone, --clone-all, --clone-from, --clone-channels, and --sync-imports
- --sync-imports carries over the import-agent sync manifest for Claude Code / Codex tree registration
- --clone-channels copies bot tokens and allowlists, but warns of potential collisions if profiles share a token
- hermes profile delete supports a -y/--yes flag to skip confirmation

## Concepts
- CLI profile management
- profile cloning
- import-agent sync manifest
- hermes profile

## Files
- `~/.hermes`

_Importance: 4 · Confidence: 1_
