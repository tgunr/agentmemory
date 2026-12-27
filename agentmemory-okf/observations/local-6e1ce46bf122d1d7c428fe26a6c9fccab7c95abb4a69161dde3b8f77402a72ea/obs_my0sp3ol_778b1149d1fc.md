---
type: CommandRun
title: Himalaya envelope list failed due to unexpected date argument
description: Cron task attempted to list Gmail envelopes for 2026-12-23
resource: agentmemory://observation/obs_my0sp3ol_778b1149d1fc
tags: ["Himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-24T00:00:09.957465+00:00
source: agentmemory
session_id: local-6e1ce46bf122d1d7c428fe26a6c9fccab7c95abb4a69161dde3b8f77402a72ea
importance: 2
confidence: 1
---
# Summary

The attempted Himalaya command used an invalid positional argument named "date" while listing Gmail envelopes. Himalaya rejected it and printed usage guidance, so no email list was returned.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-23
- Tool output: error: unexpected argument 'date' found
- Command exit code: 0
- Tool status: ok; no tool-level error

## Concepts
- Himalaya CLI
- email envelope listing

_Importance: 2 · Confidence: 1_
