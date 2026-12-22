---
type: FileRead
title: Hermes config.yaml command definitions
description: Reading /Users/davec/.hermes/profiles/default/config.yaml lines 50-77
resource: agentmemory://observation/obs_muqo5p9e_d0bb8c56f89e
tags: ["Hermes CLI configuration", "exec command definitions", "Mac mini resource management", "TurboQuant MLX context switching", "fileread"]
timestamp: 2026-10-02T07:56:17.568247+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

Read a section of the Hermes configuration file defining exec-type commands for managing a Mac mini and TurboQuant MLX workflows. The config includes memory management scripts (suspend-mini/resume-mini) for mini.local and context-switching scripts (tq_switch.sh) for turboquant-mlx-work environments, plus a process memory snapshot tool.

## Facts
- File path: /Users/davec/.hermes/profiles/default/config.yaml (372 total lines, 11858 bytes)
- Read shows lines 50-77, truncated; next offset is 78
- Config defines exec-type commands: suspend-mini, resume-mini, tq08, tq14, tq27, tq-stop, topmem, apply
- suspend-mini: bash ~/.hermes/scripts/suspend-mini.sh — Free RAM on mini.local by quitting GUI apps + stopping Ollama
- resume-mini: bash ~/.hermes/scripts/resume-mini.sh — Relaunch GUI apps + restart Ollama that /suspend-mini stopped
- tq08/tq14/tq27/tq-stop: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh with args 8, 14, 27, stop
- topmem: python3 ~/.hermes/skills/macos/python-examine/scripts/snapshot.py — Zero-token snapshot of python processes by real RSS

## Concepts
- Hermes CLI configuration
- exec command definitions
- Mac mini resource management
- TurboQuant MLX context switching

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
