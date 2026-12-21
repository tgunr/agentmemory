---
type: discovery
title: Viewed session-transfer skill for Hermes profile migration
description: skill_view tool retrieved skill definition and usage documentation
resource: agentmemory://observation/obs_mtcneil7_707f36e79472
tags: ["Hermes session migration", "SessionDB API", "SQLite database transfer", "skill_view", "discovery"]
timestamp: 2026-08-28T07:46:40.408277+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

Viewed the session-transfer skill definition via skill_view, which documents a workaround for the missing `hermes sessions import` command. The skill enables moving or copying single sessions between Hermes profiles using SQLite and includes a Python transfer script, slash command syntax, and guidance on handling column mismatches and message ID collisions.

## Facts
- Skill name: session-transfer, version 1.0.0, author: Hermes Agent, license: MIT
- Transfers individual sessions between Hermes profiles using SessionDB API and SQLite
- Works around missing `hermes sessions import` CLI command (GitHub issue #8650)
- Tags: hermes, sessions, profiles, database, migration; related skill: hermes-agent
- Platforms: linux, macos, windows
- Slash syntax: /session-transfer <session_id_or_this> <target_profile> [project_name] [source_profile]
- Script path: ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py
- Handles schema-aware column mapping, message-ID collision detection/remapping, optional project association, FTS rebuild, and count verification

## Concepts
- Hermes session migration
- SessionDB API
- SQLite database transfer
- skill_view

## Files
- `~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`

_Importance: 4 · Confidence: 1_
