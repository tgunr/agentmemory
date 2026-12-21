---
type: Observation
title: Loaded session-transfer skill for Hermes profile migration
description: Skill documentation for moving individual sessions between Hermes profiles.
resource: agentmemory://observation/obs_mtcn3ty1_ae1b4b89f916
tags: ["Hermes profiles", "SessionDB API", "SQLite schema migration", "session transfer", "message ID collision", "FTS rebuild", "PRAGMA table_info", "slash commands", "observation"]
timestamp: 2026-08-28T07:38:21.907567+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 5
confidence: 1
---
# Summary

The agent loaded the session-transfer skill documentation, which explains how to move individual sessions between Hermes profiles using SQLite and the SessionDB API because the CLI import command is missing. It covers slash syntax, bundled script usage, schema-aware mapping, and a critical message-ID collision remap step to avoid silently dropped messages.

## Facts
- Skill name is session-transfer, version 1.0.0, authored by Hermes Agent, MIT license, tagged hermes, sessions, profiles, database, migration, and related to the hermes-agent skill.
- Purpose is to transfer or copy individual sessions between Hermes profiles using the SessionDB API and SQLite, working around the missing hermes sessions import CLI command from GitHub issue #8650.
- User-facing slash syntax is /session-transfer session_id_or_this target_profile [project_name]; this means the current active session in the source profile, while an explicit session ID can be used and project_name optionally selects a destination project.
- Examples include /session-transfer this ai, /session-transfer this ai agentmemory, /session-transfer 20260706_175108_cf5f08 work, and /session-transfer 20260706_175108_cf5f08 work cc.
- The bundled script is at ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py and can be run with python3; non-this sessions from a non-active source profile take the source profile as a fourth argument.
- The script handles resolving this to the active session, auto-detecting the source profile for explicit session IDs, schema-aware column mapping, message-ID collision detection and remapping, optional destination project association, FTS rebuild, and verification of session and message counts.
- Schema differences between Hermes versions require comparing source and target columns with PRAGMA table_info, building insert values from target columns, and defaulting missing columns appropriately such as None for nullable fields and a JSON object for JSON fields.
- Message-ID collision is critical: when the source maximum message ID is at least the target maximum, IDs will collide, so source IDs must be remapped starting after the target maximum; otherwise INSERT OR IGNORE silently drops messages whose IDs already exist.
- Always verify message counts before and after the transfer; if the delta is zero, a collision likely caused messages to be dropped.

## Concepts
- Hermes profiles
- SessionDB API
- SQLite schema migration
- session transfer
- message ID collision
- FTS rebuild
- PRAGMA table_info
- slash commands

## Files
- `~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`
- `~/.hermes/skills/rare/session-transfer/references/quick-command-integration.md`

_Importance: 5 · Confidence: 1_
