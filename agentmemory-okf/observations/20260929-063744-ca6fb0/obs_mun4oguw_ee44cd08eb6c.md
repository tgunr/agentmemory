---
type: CommandRun
title: skills_list returned software-development skill catalog
description: Tool invocation with category filter "software-development"
resource: agentmemory://observation/obs_mun4oguw_ee44cd08eb6c
tags: ["software development skills catalog", "git automation", "Hermes Desktop Electron app", "Xcode AI agent integration", "DXF processing", "OpenSCAD", "V language compiler build", "commandrun"]
timestamp: 2026-09-29T20:27:42.295251+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

The skills_list tool was invoked with the software-development category filter and returned a catalog of 17 skills covering DXF processing, git automation/recovery, GitHub CLI, Hermes desktop/TUI development, Xcode agent integration, OpenSCAD, V compiler builds, and debugging methodologies. This establishes the available skill inventory for the agent's operational context.

## Facts
- 17 skills returned in the software-development category
- git-auto-commit-watcher watches repos, debounces changes into single commits per repo with AI-generated messages via `hermes --cli -z`, sends macOS notifications for untracked files, runs as a launchd agent
- git-auto-commit-watcher supports optional pre-flight shell checks (`zsh -n`, `python3 -m py_compile`) and handles submodules with pointer auto-commits and a persistent skip-set for dirty content
- hermes-desktop covers building/repacking/debugging the Hermes Desktop Electron app (apps/desktop), asar repack ship path, and WebSocket gateway-probe technique
- xcode-agents connects external AI coding agents (Kilo, Claude, Codex, Gemini) to Xcode 27 via ACP "Add Agent" flow or `xcrun mcpbridge` MCP client
- plan skill writes markdown plans to .hermes/plans/ without execution
- v-compiler-build covers building the V language compiler on macOS SMB/NFS mounts, including the gmake "Permission denied" bootstrap trap
- okf-agentmemory-index unifies Hermes+Kilo history into AgentMemory via OKF index
- Output was truncated at the "count" field

## Concepts
- software development skills catalog
- git automation
- Hermes Desktop Electron app
- Xcode AI agent integration
- DXF processing
- OpenSCAD
- V language compiler build

## Files
- `.hermes/plans/`
- `apps/desktop`

_Importance: 4 · Confidence: 1_
