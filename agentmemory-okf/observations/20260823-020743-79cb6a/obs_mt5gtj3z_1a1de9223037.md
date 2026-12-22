---
type: CommandRun
title: Hermes CLI version and installation check
description: Ran `hermes --version`, `hermes version`, and `which hermes`
resource: agentmemory://observation/obs_mt5gtj3z_1a1de9223037
tags: ["CLI version checking", "Hermes agent", "Python environment", "commandrun"]
timestamp: 2026-08-23T07:08:00.381648+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 2
confidence: 1
---
# Summary

Checked the Hermes CLI installation to confirm version and environment details. The agent is installed via git at /Users/davec/.hermes/hermes-agent, running Python 3.13.2 with OpenAI SDK 2.24.0, and is 68 commits behind the latest release.

## Facts
- Hermes Agent v0.20.5 (2026.8.19), upstream commit 16848778, local commit 86309812 (+1 carried commit)
- Install directory: /Users/davec/.hermes/hermes-agent; install method: git
- Python: 3.13.2; OpenAI SDK: 2.24.0
- 68 commits behind latest; update available via 'hermes update'
- Hermes binary located at /Users/davec/.pyenv/shims/hermes
- Exit code: 0; no errors

## Concepts
- CLI version checking
- Hermes agent
- Python environment

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.pyenv/shims/hermes`

_Importance: 2 · Confidence: 1_
