---
type: Search
title: build_bundle_invocation_message usage sites
description: Pattern search across hermes-agent repo
resource: agentmemory://observation/obs_mtf2ivuz_1eeac7e86c56
tags: ["skill bundles", "slash commands", "cron scheduler", "search"]
timestamp: 2026-08-30T00:25:30.824046+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The search located the two primary call sites for build_bundle_invocation_message: cron scheduler expansion of bundle members and CLI slash-command dispatch. Both mirror each other so bundle-aware skill resolution works consistently across cron and interactive paths.

## Facts
- Defined in agent/skill_bundles.py; re-exported via cli.py wrapper at line 4851
- cron/scheduler.py imports and calls it at line 4753 to expand skill bundles in cron job skill lists
- cli.py calls it at line 12675 when a slash command matches a skill bundle name
- cron path passes user_instruction="" and task_id from job id
- cli path passes base_cmd, user_instruction from command args, and task_id=session_id
- 235 total matches; results truncated

## Concepts
- skill bundles
- slash commands
- cron scheduler

## Files
- `/Users/davec/.hermes/hermes-agent/agent/skill_bundles.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 4 · Confidence: 1_
