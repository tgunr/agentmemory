---
type: CommandRun
title: Inspect Hermes CLI entry points and virtual environment
description: Verified hermes wrapper script and .venv Python binaries
resource: agentmemory://observation/obs_mvxvasw6_068c888d3f84
tags: ["CLI entry point", "virtual environment", "Python shebang", "shell wrapper", "darwin-arm64", "Hermes agent bootstrapping", "commandrun"]
timestamp: 2026-11-01T13:30:18.432941+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 4
confidence: 1
---
# Summary

The terminal command inspected how the Hermes CLI is wired by examining the global hermes wrapper, the project virtual environment, and the local hermes entry point. It confirmed the global command launches an embedded Python 3.14 build that delegates to .hermes/bin/hermes, while .venv provides Python 3.11 and a venv-targeted hermes shebang. This establishes the dual entry-point structure for Hermes agent execution.

## Facts
- The global hermes executable is a shell script with #!/bin/sh shebang
- It execs /Users/davec/.hermes/tools/python-3.14.9+202****1021-darwin-arm64/bin/python3 -I -c '...
- The inline Python wrapper pops PYTHONHOME and PYTHONPATH, then runs /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes
- .venv/bin contains python, python3, and python3.11
- .venv/bin/hermes has shebang #!/Users/davec/.hermes/hermes-agent/.venv/bin/python
- Environment is macOS darwin-arm64 for user davec

## Concepts
- CLI entry point
- virtual environment
- Python shebang
- shell wrapper
- darwin-arm64
- Hermes agent bootstrapping

## Files
- `/Users/davec/.hermes/hermes-agent/.venv/bin/hermes`
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python3.11`
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/Users/davec/.hermes/tools/python-3.14.9+202****1021-darwin-arm64/bin/python3`

_Importance: 4 · Confidence: 1_
