---
type: file_write
title: Documented Hermes Repository Anatomy
description: Mapping directory structures, submodules, and state separation
resource: agentmemory://observation/obs_mt9y5nqa_2aec77c40f5c
tags: ["submodule vs state separation", "gitignored runtime state", "directory anatomy", "Samba workspace convention", "file_write"]
timestamp: 2026-08-26T10:24:24.416252+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 7
confidence: 1
---
# Summary

Created a comprehensive reference document detailing the physical layout of the Hermes ecosystem. It clarifies the crucial distinction between source code (submodules) and runtime state/secrets (gitignored) to prevent credential leakage and git pollution.

## Facts
- `~/.hermes` is the home repo containing skills, plugins, profiles, and config.
- `~/.hermes/hermes-agent` is a submodule on branch `tg-main`.
- `~/.hermes/webui` is a gitignored directory for runtime state and secrets (signing keys, sessions).
- Current WebUI source is at `~/hermes-webui`, which is outside the home repo and needs to be moved to `~/.hermes/hermes-webui` as a submodule.
- State is decoupled via `HERMES_WEBUI_STATE_DIR` pointing to `~/.hermes/webui`.
- Samba profile root is `/Volumes/AI/ai/` and workspaces follow the pattern `/Volumes/AI/ai/workspace/<NAME>`.

## Concepts
- submodule vs state separation
- gitignored runtime state
- directory anatomy
- Samba workspace convention

## Files
- `/Users/davec/.hermes/profiles/ai/skills/productivity/codebase-workspace/references/anatomy.md`
- `~/.hermes`
- `~/.hermes/hermes-agent`
- `~/.hermes/webui`
- `~/hermes-webui`

_Importance: 7 · Confidence: 1_
