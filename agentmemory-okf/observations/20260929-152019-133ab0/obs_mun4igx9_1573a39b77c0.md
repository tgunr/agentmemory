---
type: CommandRun
title: Inspect Hermes installation and Python toolchain
description: Checked local Hermes agent, toolchain Python, and ~/.hermes layout
resource: agentmemory://observation/obs_mun4igx9_1573a39b77c0
tags: ["Hermes agent", "Python toolchain", "environment inspection", "commandrun"]
timestamp: 2026-09-29T20:23:02.442645+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 2
confidence: 1
---
# Summary

Ran diagnostics to locate the Hermes agent installation and inspect its Python environment. The command confirmed the active Hermes version and install path, while also showing the separate Python 3.14 toolchain under `~/.hermes/tools`.

## Facts
- `/Users/davec/.hermes/tools/python-3.14.7+20260901-darwin-arm64/bin/python3` is a symlink to `python3.14`.
- The toolchain Python reports standard library and site-packages paths under the same `.hermes/tools` prefix.
- `hermes` resolves to `/Users/davec/.pyenv/shims/hermes`.
- Hermes Agent is v0.21.5+3699.g09e6f93.dirty (2026.9.24), installed at `/Users/davec/.hermes/hermes-agent`, using Python 3.13.2.
- `/Users/davec/hermes-agent` does not exist; the actual install directory is under `~/.hermes`.
- An update is reported as available.

## Concepts
- Hermes agent
- Python toolchain
- environment inspection

_Importance: 2 · Confidence: 1_
