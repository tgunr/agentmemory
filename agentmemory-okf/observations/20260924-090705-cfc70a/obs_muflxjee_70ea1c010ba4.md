---
type: CommandRun
title: Git status and hermes_cli directory listing
description: Checked repo state on main branch and listed hermes_cli contents
resource: agentmemory://observation/obs_muflxjee_70ea1c010ba4
tags: ["git branch divergence", "hermes_cli module structure", "commandrun"]
timestamp: 2026-09-24T14:08:29.553918+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

Inspected the hermes-agent repository state: main branch is heavily ahead of origin with a clean working tree, and listed the hermes_cli module directory to understand available CLI components.

## Facts
- On branch main, diverged from tg/main with 16059 vs 1 commits each; working tree clean
- Latest commit 41fd05565a: feat(bang_shell) support ! commands in WebUI/desktop/dashboard via gateway dispatch
- main branch is ahead 16059 and behind 1 relative to origin
- hermes_cli directory contains many Python modules (active_sessions, agent_import, AGENTS.md, anon_auth, etc.)

## Concepts
- git branch divergence
- hermes_cli module structure

## Files
- `hermes_cli/`

_Importance: 3 · Confidence: 1_
