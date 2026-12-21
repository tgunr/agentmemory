---
type: CommandRun
title: Hermes terminal config inspection
description: Checked terminal backend, modal_mode, cwd, and active profile settings
resource: agentmemory://observation/obs_mtk2o4zx_2fa776296fda
tags: ["Hermes terminal config", "SSH backend", "working directory (cwd)", "commandrun"]
timestamp: 2026-09-02T12:28:26.825917+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 3
confidence: 1
---
# Summary

Ran grep and hermes config get commands to inspect the Hermes terminal configuration. The config shows an SSH-based terminal backend in auto modal mode with cwd set to /Users/davec, and a profile cwd sync script is configured. This establishes the working directory and terminal behavior context for the agent.

## Facts
- terminal.backend is ssh
- terminal.modal_mode is auto
- terminal.cwd is /Users/davec
- shell_init_files references /Users/davec/.hermes/scripts/profile_cwd_sync.sh
- docker_mount_cwd_to_workspace is false
- `hermes config get terminal.cwd` returned /Users/davec

## Concepts
- Hermes terminal config
- SSH backend
- working directory (cwd)

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profile.yaml`

_Importance: 3 · Confidence: 1_
