---
type: CommandRun
title: Remote debug execution on 10.1.2.1
description: Instrumenting e2e.sh and inspecting auth tokens
resource: agentmemory://observation/obs_mxorw2fw_a1d4fb47d589
tags: ["remote debugging", "token validation", "e2e testing", "shell instrumentation", "commandrun"]
timestamp: 2026-12-15T14:04:21.212482+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

The user injected a debug line into an end-to-end test script to capture runtime token and role information. The command also cross-referenced the resulting token fragments with the local auth/tokens.json to verify the identity associated with the active tokens.

## Facts
- Executed remote command via SSH on 10.1.2.1
- Created a debug version of e2e.sh (e2e-dbg7.sh) with injected logging
- Debug log captures TOK2 prefix and role from $R variable
- Parsed auth/tokens.json to map token prefixes to user data
- Identified two tokens for admin@carltontc.com: fbfbdca8 and 9bd1877a

## Concepts
- remote debugging
- token validation
- e2e testing
- shell instrumentation

## Files
- `/tmp/cc-reset-test/e2e.sh`
- `auth/tokens.json`

_Importance: 5 · Confidence: 1_
