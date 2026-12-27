---
type: CommandRun
title: himalaya message read fails with invalid --no-headers flag
description: Terminal command attempted to read emails 369931, 369927, 369928
resource: agentmemory://observation/obs_mxykbva2_ecbb319c9ce6
tags: ["himalaya CLI", "command line arguments", "email client", "commandrun"]
timestamp: 2026-12-22T10:30:23.258147+00:00
source: agentmemory
session_id: local-b7aa973d1ad280a653e188f12a0715ebc1b9f2d7e063215b2ec507c6a3c381b7
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read three email messages using the himalaya CLI but failed because --no-headers is not a supported flag for message read. The same argument error occurred for all three message IDs on the default account.

## Facts
- Command used himalaya message read --account default --no-headers for messages 369931, 369927, 369928
- All three reads returned error: unexpected argument --no-headers found
- himalaya message read usage requires account name and message ID as positional arguments
- Command duration was 224ms, exit code 0, is_error false

## Concepts
- himalaya CLI
- command line arguments
- email client

_Importance: 3 · Confidence: 1_
