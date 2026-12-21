---
type: CommandRun
title: Probe for secret-tool binary failed (not installed)
description: Checked PATH, /usr/bin, and /opt/homebrew/bin for secret-tool
resource: agentmemory://observation/obs_mxuj67e5_135a56ccc089
tags: ["secret-tool", "libsecret", "credential storage", "environment probe", "dependency availability check", "commandrun"]
timestamp: 2026-12-19T14:46:54.701460+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

The agent probed the environment to locate the libsecret CLI utility secret-tool, checking PATH as well as the Linux (/usr/bin) and Homebrew macOS (/opt/homebrew/bin) install paths. All checks failed with exit code 1 and no output, indicating secret-tool is not installed, so any credential lookup relying on it will need an alternative mechanism.

## Facts
- Ran: command -v secret-tool; ls -l /usr/bin/secret-tool /opt/homebrew/bin/secret-tool 2>/dev/null
- Exit code 1 with empty stdout — secret-tool is not present on PATH or at either path
- Duration 61 ms; tool: terminal; status: error

## Concepts
- secret-tool
- libsecret
- credential storage
- environment probe
- dependency availability check

## Files
- `/usr/bin/secret-tool`
- `/opt/homebrew/bin/secret-tool`

_Importance: 3 · Confidence: 1_
