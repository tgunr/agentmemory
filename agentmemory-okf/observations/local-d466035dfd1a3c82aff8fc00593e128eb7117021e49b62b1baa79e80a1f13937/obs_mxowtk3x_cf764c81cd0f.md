---
type: CommandRun
title: Search for email channel resolution logic
description: Investigating how email is prioritized and delivered in the scheduler
resource: agentmemory://observation/obs_mxowtk3x_cf764c81cd0f
tags: ["channel priority", "email delivery", "scheduler", "priority order", "commandrun"]
timestamp: 2026-12-15T16:22:22.221153+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 4
confidence: 1
---
# Summary

The user executed a complex grep command to locate where email delivery is defined and how it is prioritized within the target channel list. The initial grep showed the priority ordering but did not return immediate matches for the second part of the search within the first 15 lines.

## Facts
- Email is listed in _HOME_TARGET_PRIORITY at index 7 (after sms)
- The priority list includes: matrix, telegram, discord, slack, signal, mattermost, sms, email, dingtalk, feishu, wecom, weixin, bluebubbles, qqbot, whatsapp, whatsapp_cloud
- The command searched for email delivery patterns in cron/scheduler_delivery.py and gateway/ directories

## Concepts
- channel priority
- email delivery
- scheduler
- priority order

## Files
- `~/.hermes/hermes-agent/cron/scheduler_delivery.py`
- `~/.hermes/hermes-agent/gateway/delivery*.py`
- `~/.hermes/hermes-agent/gateway/outbound/*.py`

_Importance: 4 · Confidence: 1_
