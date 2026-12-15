---
type: CommandRun
title: IMAP verification script timeout
description: Running hermes-verify-imap.js via terminal
resource: agentmemory://observation/obs_mxo8xf3p_12e799a7ef47
tags: ["IMAP verification", "command timeout", "node.js script execution", "commandrun"]
timestamp: 2026-12-15T05:13:31.573961+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 5
confidence: 1
---
# Summary

The attempt to verify IMAP envelopes using the hermes-verify-imap.js script failed because the process timed out after 120 seconds. This resulted in an empty output file and an exit status of 124.

## Facts
- Command: timeout 120 node /tmp/hermes-verify-imap.js envelopes
- Exit code returned was 124, indicating a timeout
- The verification script produced 0 lines of output in /tmp/hermes-verify-env.txt

## Concepts
- IMAP verification
- command timeout
- node.js script execution

## Files
- `/tmp/hermes-verify-imap.js`
- `/tmp/hermes-verify-env.txt`
- `/tmp/hermes-verify-env.err`

_Importance: 5 · Confidence: 1_
