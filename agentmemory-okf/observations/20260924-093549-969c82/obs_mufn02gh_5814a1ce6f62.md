---
type: FileRead
title: Apple Foundation Models CLI license warning repeated in fm-serve.log
description: Log read shows recurring legal-notice acceptance warning
resource: agentmemory://observation/obs_mufn02gh_5814a1ce6f62
tags: ["Apple Foundation Models CLI", "legal notice and terms acceptance", "privileged license command", "server log diagnostics", "fileread"]
timestamp: 2026-09-24T14:38:27.177783+00:00
source: agentmemory
session_id: 20260924_093549_969c82
importance: 3
confidence: 1
---
# Summary

Reading /tmp/fm-serve.log revealed a repeated operational warning rather than a normal request or error trace. The log indicates the Apple Foundation Models CLI license/terms have not been accepted at the machine level, which would need privileged action such as 'sudo fm license'.

## Facts
- /tmp/fm-serve.log contains repeated warnings that the Apple Foundation Models CLI Legal Notice & Terms have not been agreed to.
- The warning states acceptance applies to every user on the machine and must be run as a privileged user.
- It suggests running 'sudo fm license' to agree.
- The warning appears many times consecutively in the log.

## Concepts
- Apple Foundation Models CLI
- legal notice and terms acceptance
- privileged license command
- server log diagnostics

## Files
- `/tmp/fm-serve.log`

_Importance: 3 · Confidence: 1_
