---
type: CommandRun
title: Search Gmail for urgent subjects
description: Running himalaya envelope search via terminal
resource: agentmemory://observation/obs_mxpq75g5_3edf71f20ddf
tags: ["CLI email client", "himalaya envelope", "Gmail search", "commandrun"]
timestamp: 2026-12-16T06:04:45.269003+00:00
source: agentmemory
session_id: local-0b180f65aa0b59ef8dc346ded332378b32330f8e1b4329be472de44dec070be8
importance: 2
confidence: 1
---
# Summary

The user attempted to search for urgent emails in their Gmail account using the himalaya CLI tool. The command executed successfully but returned no matching emails in the output table.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail 'subject urgent'
- The search returned an empty result set (no emails found matching the criteria)
- Exit code: 0

## Concepts
- CLI email client
- himalaya envelope
- Gmail search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
