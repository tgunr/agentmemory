---
type: CommandRun
title: Checked gnome-keyring daemon and keyring tooling
description: Probe of running keyring daemon, seahorse/gnome-keyring-daemon binaries, and ~/.local/share/keyrings
resource: agentmemory://observation/obs_mxuj6kcg_394c7aa09d3f
tags: ["gnome-keyring", "keyring secret storage", "Linux credential management", "environment variable passthrough", "commandrun"]
timestamp: 2026-12-19T14:47:11.488195+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

The agent inspected the desktop secret-storage environment by checking whether gnome-keyring-daemon is running and probing for the seahorse and gnome-keyring-daemon binaries plus the ~/.local/share/keyrings directory. The daemon is active, and the shell environment carries many Hermes runtime passthrough credential variables. The remaining results were truncated in the captured output, so binary availability and keyring directory contents remain unverified.

## Facts
- Command: pgrep -af gnome-keyring | head; command -v seahorse gnome-keyring-daemon; ls -l ~/.local/share/keyrings; id -u
- gnome-keyring-daemon is running as PID 12320 with args: --start
- A bash -c process (PID 133536) exposes runtime passthrough env vars (prefixed _HERMES_RUNTIME_PASSTHROUGH_*) for API keys/tokens (e.g. BRAVE_API_KEY, BWS_ACCESS_TOKEN, CUA_API_KEY, ELEVENLABS_API_KEY, EXA_API_KEY, FIRECRAWL_API_KEY, HERMES_GOOGLE_OAUTH_*, OPENROUTER_API_KEY, OP_SERVICE_ACCOUNT_TOKEN, TAVILY_API_KEY) as *_PRESENT / *_VALUE pairs
- Tool output was truncated before the command -v, ls keyrings, and id -u results were shown
- Call succeeded (status ok, 407ms)

## Concepts
- gnome-keyring
- keyring secret storage
- Linux credential management
- environment variable passthrough

## Files
- `~/.local/share/keyrings`

_Importance: 3 · Confidence: 1_
