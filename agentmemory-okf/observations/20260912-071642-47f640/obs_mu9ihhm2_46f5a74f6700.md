---
type: CommandRun
title: Inspected hermes shim and pyenv versions
description: Terminal command run to examine hermes binary and installed Python versions
resource: agentmemory://observation/obs_mu9ihhm2_46f5a74f6700
tags: ["pyenv shims", "Python version management", "commandrun"]
timestamp: 2026-09-20T07:45:24.838303+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to inspect the hermes executable and list pyenv Python versions. Discovered that hermes is a pyenv shim that delegates to pyenv exec, and confirmed three Python versions are installed: system, 3.12.3, and 3.13.2.

## Facts
- The hermes command is a pyenv shim located at /Users/davec/.pyenv/shims/hermes
- The shim delegates to /opt/homebrew/opt/pyenv/bin/pyenv exec "$program" "$@"
- PYENV_ROOT is set to /Users/davec/.pyenv
- Available Python versions via pyenv: system, 3.12.3, 3.13.2
- Environment is macOS (Homebrew at /opt/homebrew, user davec)

## Concepts
- pyenv shims
- Python version management

## Files
- `/Users/davec/.pyenv/shims/hermes`
- `/opt/homebrew/opt/pyenv/bin/pyenv`

_Importance: 3 · Confidence: 1_
