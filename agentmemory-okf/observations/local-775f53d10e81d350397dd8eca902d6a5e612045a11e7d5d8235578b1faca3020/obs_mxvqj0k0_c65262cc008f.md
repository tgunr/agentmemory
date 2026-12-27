---
type: CommandRun
title: himalaya message read fails with unsupported --preview flag
description: Reading emails 369766, 369752, 369740, 369760 with himalaya CLI
resource: agentmemory://observation/obs_mxvqj0k0_c65262cc008f
tags: ["CLI email client", "himalaya", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-20T11:00:35.855327+00:00
source: agentmemory
session_id: local-775f53d10e81d350397dd8eca902d6a5e612045a11e7d5d8235578b1faca3020
importance: 3
confidence: 1
---
# Summary

A shell loop tried to read four emails using the himalaya CLI with a --preview flag, but every invocation failed because the flag is not recognized by the installed binary. The tool's usage indicates message read only accepts --account and a positional message ID. The command exit code was 0 since error output was redirected to stdout.

## Facts
- Command attempted to read four email messages using himalaya message read --account default <id> --preview
- All four attempts (IDs 369766, 369752, 369740, 369760) failed with error: unexpected argument '--preview' found
- Correct usage shown: himalaya message read --account <NAME> <ID>
- Exit code was 0 despite errors because stderr was merged into stdout via 2&>1

## Concepts
- CLI email client
- himalaya
- command-line argument parsing

_Importance: 3 · Confidence: 1_
