---
type: CommandRun
title: Inspected Hermes terminal config and running processes
description: Diagnostic look at ~/.hermes/config.yaml terminal settings, Hermes processes, and TUI working directories
resource: agentmemory://observation/obs_mtk2xx6a_d892e1ae5c95
tags: ["Hermes agent configuration", "SSH terminal backend", "process inspection", "working directory sync", "shell init files", "commandrun"]
timestamp: 2026-09-02T12:36:03.247258+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 1
---
# Summary

Inspected the Hermes terminal backend configuration and active processes to diagnose session/working-directory behavior. The config uses an SSH backend with auto modal mode and a cwd-sync profile script, while several TUI, CLI, and serve processes run and report /Volumes/davec as their cwd.

## Facts
- ~/.hermes/config.yaml lines 152-158 set terminal.backend to ssh, modal_mode auto, timeout 180, env_passthrough empty, home_mode auto, and shell_init_files to ["/Users/davec/.hermes/scripts/profile_cwd_sync.sh"].
- Running Hermes processes include PID 6513 (python -m tui_gateway.entry), PID 6512 (node UI-TUI entry.js), PID 63202 (python -m hermes_cli.main), plus multiple hermes serve and hermes --profile instances (PIDs 12098, 80118, 29818, 5441).
- An SSH control socket exists at /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh/4f65357d40288770.sock, owned by ssh PID 78188.
- Checked Hermes TUI process working directories resolve to /Volumes/davec for PIDs 360, 362, 365, 368, and 376.

## Concepts
- Hermes agent configuration
- SSH terminal backend
- process inspection
- working directory sync
- shell init files

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
