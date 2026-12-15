---
type: CommandRun
title: Himalaya command failed
description: Attempted to list envelopes using invalid CLI arguments
resource: agentmemory://observation/obs_mvmeqyi1_5d36b413a1c9
tags: ["CLI argument error", "Himalaya CLI", "commandrun"]
timestamp: 2026-10-24T13:01:30.789130+00:00
source: agentmemory
session_id: local-f47c2d13a98afdbeb575098ff03fd8b89124abaf766f0f6ba28bed6c37f6ad32
importance: 2
confidence: 1
---
# Summary

The attempt to retrieve a JSON list of envelopes via the Himalaya CLI failed because the --output flag is not a valid global or command argument. The user needs to check the correct syntax using --help.

## Facts
- Command used: himalaya --output json envelope list --account default --page-size 40 after 2026-10-22
- Error: unexpected argument '--output' found
- Exit code: 2

## Concepts
- CLI argument error
- Himalaya CLI

_Importance: 2 · Confidence: 1_
