---
type: Error
title: execute_code blocked by cron security policy
description: Unattended cron session attempted to run himalaya CLI via Python subprocess
resource: agentmemory://observation/obs_my2xutlz_98dda486893f
tags: ["Security policy / sandboxing", "Cron unattended execution", "Subprocess blocking", "himalaya CLI", "error"]
timestamp: 2026-12-25T12:00:07.271283+00:00
source: agentmemory
session_id: local-af7e21cd21c69d9432febb5b14f16f387d15a78e933d69db4b5cc9b0dd33e748
importance: 5
confidence: 1
---
# Summary

An execute_code call running in an unattended cron session was blocked by the security policy before execution. The Python code intended to invoke the himalaya email CLI to check version and list envelopes for default and gmail accounts, but subprocess usage is prohibited in cron without user approval. The block prevents arbitrary local code execution in contexts where no user is present to authorize it.

## Facts
- Tool execute_code was blocked with status error in an unattended cron session
- Blocked Python code attempted to run /opt/homebrew/bin/himalaya --version and envelope list commands
- Target email accounts were 'default' and 'gmail' via himalaya CLI
- Error message cites subprocess calls bypassing shell-string approval checks as the block reason
- Tool call ID: call_87c3c454d1f2f18763fe07c2; task ID: cron:4146a8cc1cca:9646c5b664bb4e788b21db78d79ae69c
- Duration: 33ms; no tool calls were made
- Suggested remediation: use normal tools or set approvals.cron_mode: approve for trusted cron profiles

## Concepts
- Security policy / sandboxing
- Cron unattended execution
- Subprocess blocking
- himalaya CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
