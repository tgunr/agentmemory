---
type: CommandRun
title: Apple Foundation Models CLI license not accepted
description: sudo fm license fails to present agreement without a TTY
resource: agentmemory://observation/obs_mufn0le9_6fb898b3cccd
tags: ["Apple Foundation Models CLI", "license agreement", "TTY requirement", "non-interactive terminal", "CLI setup", "commandrun"]
timestamp: 2026-09-24T14:38:51.723832+00:00
source: agentmemory
session_id: 20260924_093549_969c82
importance: 3
confidence: 1
---
# Summary

The agent ran `sudo fm license` to accept the Apple Foundation Models CLI license, but the command could not display the agreement since the tool has no attached TTY. The user must run the command manually in an interactive terminal before the Foundation Models CLI can be used.

## Facts
- Command executed: sudo fm license (timeout 30s)
- Exit code 0, but output reports the Apple Foundation Models CLI Legal Notice & Terms have not been agreed to
- Because no terminal is attached, the agreement cannot be presented
- CLI instructs the user to run 'sudo fm license' in an actual terminal to review and agree

## Concepts
- Apple Foundation Models CLI
- license agreement
- TTY requirement
- non-interactive terminal
- CLI setup

_Importance: 3 · Confidence: 1_
