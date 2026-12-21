---
type: file_write
title: Wrote bash interpreter probe matrix script
description: Diagnostic script to test Python candidates under launchd-identical env
resource: agentmemory://observation/obs_muuq9b1u_085f373e679c
tags: ["shell script", "Python interpreter probe", "launchd environment", "bootstrap gate", "file_write"]
timestamp: 2026-10-05T04:06:09.711843+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A bash script was written to systematically test candidate Python interpreters under a launchd-identical minimal environment. It checks executability, runs a prefix verification script, and evaluates the exact bootstrap gate via hermes-verify-combo.py, capturing all output to a results file. This supports debugging interpreter selection for the Hermes agent bootstrap process.

## Facts
- Wrote /tmp/hermes-interp-matrix.sh (resolved to /private/tmp/hermes-interp-matrix.sh), 1741 bytes
- Script probes 5 Python interpreters: .venv, hermes-agent venv, hermes-webui venv, pyenv 3.13.2, pyenv 3.12.3
- Uses env -i with launchd-identical PATH/HOME/HERMES vars to run /tmp/hermes-verify-prefix.py and /tmp/hermes-verify-combo.py per interpreter
- Results written to /tmp/hermes-interp-results.txt
- Write verified, dirs created, lint skipped for .sh files

## Concepts
- shell script
- Python interpreter probe
- launchd environment
- bootstrap gate

## Files
- `/tmp/hermes-interp-matrix.sh`

_Importance: 5 · Confidence: 1_
