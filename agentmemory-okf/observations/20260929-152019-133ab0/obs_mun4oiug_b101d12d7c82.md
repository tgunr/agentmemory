---
type: CommandRun
title: Inspect Hermes installation and version info
description: Checked pyenv shim, bootstrap module, and installed package layout
resource: agentmemory://observation/obs_mun4oiug_b101d12d7c82
tags: ["Hermes agent", "pyenv shim", "editable install", "Happy Eyeballs", "commandrun"]
timestamp: 2026-09-29T20:27:44.871136+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 2
confidence: 1
---
# Summary

Inspected the Hermes agent installation to determine its version, install method, and runtime environment. Confirmed it's a git-based install at v0.21.5 dirty with Python 3.13.2, with an editable package marker in site-packages.

## Facts
- Hermes Agent v0.21.5+3699.g09e6f93.dirty (2026.9.24), upstream 2ecc90df, local 09e6f933 (+1 carried commit)
- Install directory: /Users/davec/.hermes/hermes-agent, install method: git
- Python: 3.13.2, OpenAI SDK: 2.24.0
- Pyenv shim at /Users/davec/.pyenv/shims/hermes delegates to /Users/davec/.pyenv/versions/3.13.2/bin/hermes
- Editable install marker present: hermes-agent-0.18.2 in site-packages via .pth finder
- hermes_bootstrap.py handles Windows UTF-8 stdio, import-path hardening, lazy-install target, Happy Eyeballs connects; stdlib only

## Concepts
- Hermes agent
- pyenv shim
- editable install
- Happy Eyeballs

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_bootstrap.py`
- `/Users/davec/.pyenv/shims/hermes`

_Importance: 2 · Confidence: 1_
