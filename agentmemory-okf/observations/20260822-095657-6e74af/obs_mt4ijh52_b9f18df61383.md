---
type: CommandRun
title: Check Hermes profile config symlinks and git tracking
description: cwd: /Users/davec/.hermes
resource: agentmemory://observation/obs_mt4ijh52_b9f18df61383
tags: ["symlink detection", "git file tracking", "configuration profiles", "commandrun"]
timestamp: 2026-08-22T15:08:24.322639+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

Verified that all 9 Hermes profile config files are regular files rather than symlinks, and confirmed git tracking status: the develop profile config is untracked while the default config.yaml is tracked. This reveals the current state of profile configuration management.

## Facts
- 9 profiles checked: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- All profile config files (~/.hermes/profiles/$p/config.yaml) are regular files, not symlinks
- profiles/develop/config.yaml is NOT tracked in git (pathspec did not match)
- config.yaml (default) IS tracked in git
- Command exit code: 0

## Concepts
- symlink detection
- git file tracking
- configuration profiles

## Files
- `~/.hermes/profiles/*/config.yaml`
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
