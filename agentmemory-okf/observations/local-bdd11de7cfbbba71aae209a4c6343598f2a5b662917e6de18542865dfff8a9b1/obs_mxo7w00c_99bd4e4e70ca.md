---
type: Error
title: Terminal command timeout
description: himalaya envelope list command exceeded 75s limit
resource: agentmemory://observation/obs_mxo7w00c_99bd4e4e70ca
tags: ["command timeout", "himalaya CLI", "Gmail API", "error"]
timestamp: 2026-12-15T04:44:25.740252+00:00
source: agentmemory
session_id: local-bdd11de7cfbbba71aae209a4c6343598f2a5b662917e6de18542865dfff8a9b1
importance: 3
confidence: 1
---
# Summary

The attempt to list Gmail envelopes using the himalaya CLI timed out because the execution duration exceeded the configured 75-second limit. The operation failed before returning any data.

## Facts
- Command: himalaya envelope list --account gmail --page 1 --page-size 10 --json 2>&1 | head -c 4000; echo DONE
- Exit code: 124 (timeout)
- Timeout threshold: 75s
- Actual duration: 75357ms

## Concepts
- command timeout
- himalaya CLI
- Gmail API

_Importance: 3 · Confidence: 1_
