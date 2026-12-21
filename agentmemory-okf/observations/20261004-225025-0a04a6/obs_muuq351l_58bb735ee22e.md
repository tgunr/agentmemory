---
type: CommandRun
title: Test clean-environment execution with env -i
description: Verified env -i runs echo successfully and isolates exported variables
resource: agentmemory://observation/obs_muuq351l_58bb735ee22e
tags: ["env -i clean environment", "environment isolation", "shell command execution", "commandrun"]
timestamp: 2026-10-05T04:01:21.991028+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 2
confidence: 1
---
# Summary

Tested running commands with a fully stripped environment via env -i, setting only PATH, HOME, and an optional FOO variable. The invocation succeeded (rc=0) and the child env output showed exactly the three supplied variables, confirming clean, reproducible environment isolation.

## Facts
- Command: /usr/bin/env -i PATH=/bin HOME=/Users/davec /bin/echo OK-plain; echo "rc=$?"; /usr/bin/env -i PATH=/bin HOME=/Users/davec FOO=bar /usr/bin/env | sort | head
- Output "OK-plain" confirms /bin/echo runs with a stripped environment using absolute path
- Exit code rc=0 for the plain env -i invocation
- env -i with FOO=bar produced sorted env containing only FOO=bar, HOME=/Users/davec, PATH=/bin
- No inherited environment variables leaked into the child process

## Concepts
- env -i clean environment
- environment isolation
- shell command execution

_Importance: 2 · Confidence: 1_
