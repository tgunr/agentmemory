---
type: CommandRun
title: Hermes system state inspection via terminal commands
description: Checked launchd, processes, gateway logs, git status, and build artifacts
resource: agentmemory://observation/obs_mvulmqkl_428b5a534d67
tags: ["launchd services", "Hermes desktop app", "gateway logging", "git branch and commit history", "desktop build artifacts", "commandrun"]
timestamp: 2026-10-30T06:36:20.608977+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

Ran a batch of diagnostic terminal commands to inspect the Hermes application environment. Confirmed Hermes desktop app is running, the host gateway is active serving multiple profiles, the repo is on a feature branch for session profile moves, and recent desktop build artifacts are present. This establishes the current runtime and code state for the Hermes system.

## Facts
- launchd lists hermes services: application.com.nousresearch.hermes.902454676.902454679, hermes.oneshot.relaunch, hermes-deferred-gw-restart, ai.hermes.gateway, ai.hermes.basic-memory-obsidian-backfill
- Hermes desktop app running at PID 38117 from ~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app (uptime 38:19)
- Gateway log shows host gateway PID 23651 serving profiles: default, ai, cc, designer, ollama, systems, worker
- Git branch is fix/session-move-to-profile...tg/fix/session-move-to-profile with last commit e71d1e93f9 feat(desktop,gateway): move a session to another profile from the row menu
- Build artifacts exist in ~/.hermes/hermes-agent/apps/desktop/dist including hermes-build.json, native, node_modules, preview-guest-preload.js, electron-preload.js

## Concepts
- launchd services
- Hermes desktop app
- gateway logging
- git branch and commit history
- desktop build artifacts

## Files
- `~/.hermes/hermes-agent`
- `~/.hermes/logs/gateway.log`
- `~/.hermes/hermes-agent/apps/desktop/dist`

_Importance: 5 · Confidence: 1_
