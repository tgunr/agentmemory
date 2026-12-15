---
type: Error
title: Terminal command timeout
description: DNS lookup via dig failed due to execution timeout
resource: agentmemory://observation/obs_mxo72g0g_d3a07e79f1c5
tags: ["DNS lookup", "command timeout", "dig utility", "error"]
timestamp: 2026-12-15T04:21:26.800354+00:00
source: agentmemory
session_id: local-4bf7b8fd83a2181d88a60cc46e4baf7c118e0d75208a3d6bccc1c67d6e8ec4bf
importance: 2
confidence: 1
---
# Summary

The attempt to perform a DNS lookup for imap.gmail.com using the dig command timed out after the 30s threshold. This prevented the command from completing and returning the expected DNS records or exit status.

## Facts
- Command: dig +short +time=3 +tries=1 imap.gmail.com; echo DIG-DONE:$?
- Timeout limit set to 30 seconds
- Exit code 124 indicates a timeout occurred
- Duration of attempt: 31361ms

## Concepts
- DNS lookup
- command timeout
- dig utility

_Importance: 2 · Confidence: 1_
