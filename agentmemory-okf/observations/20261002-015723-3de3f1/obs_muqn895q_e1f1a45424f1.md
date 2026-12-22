---
type: CommandRun
title: Investigation of pyenv 3.13.2 runtime usage
description: Terminal diagnostic via hermes_tools.terminal
resource: agentmemory://observation/obs_muqn895q_e1f1a45424f1
tags: ["pyenv", "launchd LaunchAgents", "PYENV_VERSION environment injection", "hermes runtime uv Python", "editable install .pth", "commandrun"]
timestamp: 2026-10-02T07:30:17.052412+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal script checked whether pyenv Python 3.13.2 is actively used as a runtime. It found four launchd LaunchAgents referencing pyenv/3.13.2, but the Hermes runtime itself uses Python 3.14.7 managed by uv, not pyenv. PYENV_VERSION=3.13.2 is set via launchctl user environment rather than shell rc files, and pyenv 3.13.2 has an editable hermes_agent 0.18.2 installation present.

## Facts
- Four launchd LaunchAgents reference pyenv/3.13.2: com.davec.hermes.gitautocommit, com.mcp.memory-server, ai.hermes.basic-memory-obsidian-backfill, ai.hermes.gateway
- No crontab entries exist for python/pyenv/3.13
- Hermes runtime uses Python 3.14.7 from ~/.hermes/tools/python-3.14.7+.../bin via uv 0.12.3, not pyenv 3.13.2
- pyenv 3.13.2 site-packages contains an editable hermes_agent-0.18.2 install (.pth file and module finder)
- PYENV_VERSION=3.13.2 is injected via launchctl user environment, not shell rc files (.zshrc, .zshenv, .zprofile, .profile, .bash_profile)

## Concepts
- pyenv
- launchd LaunchAgents
- PYENV_VERSION environment injection
- hermes runtime uv Python
- editable install .pth

## Files
- `~/.pyenv/versions/3.13.2/lib/python3.13/site-packages/__editable__.hermes_agent-0.18.2.pth`
- `~/.hermes/installs/977a2b64e85cdb79/environments/19ec23bd331c4f55a444aa2ba4fad79b/venv/pyvenv.cfg`
- `~/Library/LaunchAgents/com.davec.hermes.gitautocommit.plist`
- `~/Library/LaunchAgents/com.mcp.memory-server.plist`
- `~/Library/LaunchAgents/ai.hermes.basic-memory-obsidian-backfill.plist`
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 5 · Confidence: 1_
