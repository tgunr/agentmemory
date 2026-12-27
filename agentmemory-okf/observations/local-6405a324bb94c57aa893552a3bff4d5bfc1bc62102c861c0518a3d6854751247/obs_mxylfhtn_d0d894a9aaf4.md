---
type: CommandRun
title: himalaya message read failed due to invalid --preview flag
description: Attempted to preview two email messages (IDs 369931 and 369800)
resource: agentmemory://observation/obs_mxylfhtn_d0d894a9aaf4
tags: ["himalaya CLI", "email reading", "CLI argument error", "commandrun"]
timestamp: 2026-12-22T11:01:12.059108+00:00
source: agentmemory
session_id: local-6405a324bb94c57aa893552a3bff4d5bfc1bc62102c861c0518a3d6854751247
importance: 3
confidence: 1
---
# Summary

A cron task attempted to read two email messages via himalaya CLI using a non-existent --preview flag. The flag is unsupported; the correct usage is `himalaya message read --account <NAME> <ID>`. No email content was returned, so the reads need to be retried without --preview.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default --preview $id for IDs 369931 and 369800
- Exit code 0 (script itself succeeded), but himalaya reported errors for both IDs
- Error: unexpected argument '--preview' found; usage is `himalaya message read --account <NAME> <ID>`
- No message content was retrieved

## Concepts
- himalaya CLI
- email reading
- CLI argument error

_Importance: 3 · Confidence: 1_
