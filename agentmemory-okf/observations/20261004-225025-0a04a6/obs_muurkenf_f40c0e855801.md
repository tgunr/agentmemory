---
type: CommandRun
title: Hermes hijack verification across multiple Python environments
description: Ran launchd bootstrap and checked result logs for Hermes injection status
resource: agentmemory://observation/obs_muurkenf_f40c0e855801
tags: ["Python sitecustomize/usercustomize hooks", "launchd bootstrap gui", "Hermes agent injection detection", "venv environment inspection", "commandrun"]
timestamp: 2026-10-05T04:42:47.206538+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

Executed a Hermes hijack verification command that bootstrapped a launchd plist and polled for a result JSON. The output shows four Python virtual/conda environments were inspected for Hermes injection; none had sitecustomize/usercustomize hooks installed and all Popen calls reported has_hermes=False. The command was initially blocked by a security scan (nested shell analysis, mass deletion in /tmp) and required explicit user approval before running.

## Facts
- Command removed /tmp/hermes-hijack-result.json, .out.log, .err.log then bootstrapped /tmp/local.hermes.verify.hijack.plist via launchctl
- Result file appeared after ~2 seconds
- Four Python environments tested: venv313 (3.13.2), agentvenv311 (3.11.15), webuivenv311 (3.11.11), pyenv313base (3.13.2)
- All environments report hooks sitecustomize=None usercustomize=None and Popen has_hermes=False
- Result written to /tmp/hermes-hijack-result.json; stderr was empty
- Command required user approval due to security scan: nested executable body unresolved, destructive deletion in /tmp, burst of 3 deletions within 20s

## Concepts
- Python sitecustomize/usercustomize hooks
- launchd bootstrap gui
- Hermes agent injection detection
- venv environment inspection

## Files
- `/tmp/hermes-hijack-result.json`
- `/tmp/hermes-hijack.out.log`
- `/tmp/hermes-hijack.err.log`
- `/tmp/local.hermes.verify.hijack.plist`
- `/tmp/hermes-hijack-child.py`

_Importance: 5 · Confidence: 1_
