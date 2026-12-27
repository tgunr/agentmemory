---
type: Error
title: Curator rejected write_file for user-owned skill macos-integrations
description: skill_manage operation refused: skill not curator-managed
resource: agentmemory://observation/obs_mu5ogcn2_26eeec437abd
tags: ["skill curation and adoption", "hermes curator adopt", "user-owned skills access control", "error"]
timestamp: 2026-09-17T15:21:24.727995+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

The skill_manage tool attempted to write_file for the macos-integrations skill but was refused because the skill is user-owned (created_by=None) and not curator-managed. Autonomous curation cannot modify user-owned skills. The operator must explicitly adopt the skill via `hermes curator adopt macos-integrations` before the curator can write to it.

## Facts
- Skill name: macos-integrations
- Attempted action: write_file with category apple
- Error: skill is not curator-managed (created_by=None)
- User-owned skills are off-limits to autonomous curation
- Required remediation: run `hermes curator adopt macos-integrations`
- Intended content involved Apple Messages/iMessage evidence export from chat.db

## Concepts
- skill curation and adoption
- hermes curator adopt
- user-owned skills access control

## Files
- `macos-integrations`

_Importance: 5 · Confidence: 1_
