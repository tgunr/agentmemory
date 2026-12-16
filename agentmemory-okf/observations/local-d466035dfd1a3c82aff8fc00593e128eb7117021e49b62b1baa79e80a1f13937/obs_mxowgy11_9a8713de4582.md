---
type: CommandRun
title: Search for email delivery implementation
description: Searching codebase for email channel usage and adapter patterns
resource: agentmemory://observation/obs_mxowgy11_9a8713de4582
tags: ["email delivery implementation", "channel pattern", "scheduler delivery", "EmailAdapter", "commandrun"]
timestamp: 2026-12-15T16:12:33.733266+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 4
confidence: 0.9
---
# Summary

The agent executed a grep search to locate how email delivery is implemented within the hermes-agent project. It specifically checked the scheduler and searched for patterns like 'EmailAdapter' or 'mail_adapter' across gateway, cron, and tools directories.

## Facts
- cron/scheduler_delivery.py uses 'email' as one of many supported channels (matrix, telegram, discord, slack, signal, mattermost, sms, email, dingtalk)
- The grep command for finding email implementation details returned no immediate matches in the first 15 lines of the specified directories

## Concepts
- email delivery implementation
- channel pattern
- scheduler delivery
- EmailAdapter

## Files
- `~/.hermes/hermes-agent/cron/scheduler_delivery.py`

_Importance: 4 · Confidence: 0.9_
