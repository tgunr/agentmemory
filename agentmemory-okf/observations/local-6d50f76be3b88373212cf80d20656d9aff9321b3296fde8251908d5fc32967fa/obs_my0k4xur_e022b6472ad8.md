---
type: Error
title: himalaya message read rejected --preview flag
description: Attempted to read gmail messages 114954 and 114935
resource: agentmemory://observation/obs_my0k4xur_e022b6472ad8
tags: ["himalaya CLI", "email message read", "CLI argument error", "error"]
timestamp: 2026-12-23T20:00:32.355785+00:00
source: agentmemory
session_id: local-6d50f76be3b88373212cf80d20656d9aff9321b3296fde8251908d5fc32967fa
importance: 3
confidence: 1
---
# Summary

A loop attempted to preview two Gmail messages via himalaya using unsupported `--preview` and `--header` flags. The CLI only accepts `--account` and the message ID, so both reads failed without retrieving content. The flags must be removed or an alternative output approach used.

## Facts
- Command ran `himalaya message read --account gmail --preview --header From --header Subject --header Date $id` for ids 114954 and 114935
- CLI error: unexpected argument '--preview' found
- Correct usage is `himalaya message read --account <NAME> <ID>`
- Both reads failed; no message content was retrieved
- Overall shell exit code was 0 because errors were printed inside the loop

## Concepts
- himalaya CLI
- email message read
- CLI argument error

_Importance: 3 · Confidence: 1_
