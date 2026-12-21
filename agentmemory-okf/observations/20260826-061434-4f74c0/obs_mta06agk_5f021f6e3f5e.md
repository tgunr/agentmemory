---
type: CommandRun
title: Located hermes executable via pyenv shims
description: Ran which/type/PATH inspection to find the hermes binary
resource: agentmemory://observation/obs_mta06agk_5f021f6e3f5e
tags: ["PATH environment variable", "executable lookup", "pyenv shims", "commandrun"]
timestamp: 2026-08-26T11:20:53.106280+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 2
confidence: 1
---
# Summary

The agent ran a shell command to locate the hermes executable and inspect the PATH. The output confirms hermes resolves to a pyenv shim at /Users/davec/.pyenv/shims/hermes, meaning pyenv is managing the hermes installation on this macOS system.

## Facts
- hermes is located at /Users/davec/.pyenv/shims/hermes
- Confirmed by both `which hermes` and `type hermes` commands
- PATH includes /Users/davec/.pyenv/shims and /Users/davec/.pyenv/bin
- Other PATH entries include bun, conda, cargo, nvm/node, and various Homebrew opt directories

## Concepts
- PATH environment variable
- executable lookup
- pyenv shims

## Files
- `/Users/davec/.pyenv/shims/hermes`

_Importance: 2 · Confidence: 1_
