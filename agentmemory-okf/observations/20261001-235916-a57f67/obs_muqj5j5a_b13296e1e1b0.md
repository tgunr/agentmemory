---
type: CommandRun
title: Multiple Python3 installations discovered
description: User ran command to locate all python3 binaries on macOS system
resource: agentmemory://observation/obs_muqj5j5a_b13296e1e1b0
tags: ["Python environment management", "virtual environments (venv)", "pyenv", "Python interpreter discovery", "commandrun"]
timestamp: 2026-10-02T05:36:11.564721+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to enumerate all python3 executables on the user's macOS system. The output reveals a complex Python environment setup with multiple venvs, pyenv-managed versions, hermes-managed Python 3.14, Homebrew Python, and the system Python. This matters for understanding which Python interpreter the AI coding agent should use for code execution and tool operations.

## Facts
- Found 7 python3 installations across venv, pyenv, hermes tools, homebrew, and system paths
- Primary venv python at /Users/davec/.hermes/hermes-agent/venv/bin/python3
- Python 3.14.7+20240901-darwin-arm64 located at /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3
- pyenv manages Python 3.13.2 at /Users/davec/.pyenv/versions/3.13.2/bin/python3
- System Python also available at /usr/bin/python3
- Command exit code was 0 with no errors

## Concepts
- Python environment management
- virtual environments (venv)
- pyenv
- Python interpreter discovery

## Files
- `/Users/davec/.hermes/hermes-agent/venv/bin/python3`
- `/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3`
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/19ec23bd331c4f55a444aa2ba4fad79b/venv/bin/python3`
- `/Users/davec/.pyenv/versions/3.13.2/bin/python3`
- `/Users/davec/.pyenv/shims/python3`
- `/opt/homebrew/bin/python3`
- `/usr/bin/python3`

_Importance: 3 · Confidence: 1_
