---
type: file_write
title: Create session transfer quick command documentation
description: Documentation for /session-transfer slash command integration
resource: agentmemory://observation/obs_mtcmtdar_13f48209cdc8
tags: ["slash commands", "quick command dispatcher", "positional parameters", "session transfer", "sqlite3 verification", "file_write"]
timestamp: 2026-08-28T07:30:13.771268+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

Created a reference guide for integrating the session transfer functionality as a quick command. This includes syntax examples, YAML configuration patterns for the Hermes dispatcher, and a Python script snippet for verifying session integrity in the target profile's database.

## Facts
- Slash command syntax: /session-transfer <session_id_or_this> <target_profile> [project_name] [source_profile]
- Uses "$@" in YAML configuration to ensure all arguments are forwarded as positional parameters
- The dispatcher only expands $1 and $@; others are passed literally
- Target session verification can be done via sqlite3 queries on the target profile's state.db

## Concepts
- slash commands
- quick command dispatcher
- positional parameters
- session transfer
- sqlite3 verification

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md`

_Importance: 4 · Confidence: 1_
