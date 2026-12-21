---
type: CommandRun
title: Hermes version check failed; gateway health verified
description: Ran in ~/.hermes/hermes-agent via .venv/bin/hermes
resource: agentmemory://observation/obs_mt5ivk7p_50ab20fc49fe
tags: ["CLI subcommand validation", "gateway health check", "launchd supervision", "git status", "commandrun"]
timestamp: 2026-08-23T08:05:34.352913+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 4
confidence: 1
---
# Summary

The agent tried to confirm the running Hermes version with `hermes version`, but `version` is not a valid subcommand. It then successfully verified gateway health via `hermes gateway status`, confirming the gateway is supervised by launchd (PID 5844) with a matching service definition. Finally, it confirmed the git checkout remains on branch tg-main with a clean working tree.

## Facts
- `hermes version` is not a valid CLI subcommand; valid subcommands include chat, gateway, status, doctor, etc.
- `hermes gateway status` succeeded: launchd plist at /Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist
- Gateway is supervised by launchd with PID 5844; service definition matches current Hermes install
- Git checkout is on branch tg-main with a clean working tree (git status -s empty)

## Concepts
- CLI subcommand validation
- gateway health check
- launchd supervision
- git status

## Files
- `~/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
