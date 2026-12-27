---
type: CommandRun
title: Searched for process_message implementations in gateway platforms
description: grep for process_message/_process_message across gateway/*.py excluding tests
resource: agentmemory://observation/obs_mufcq3jd_a8f105a91f97
tags: ["message processing pipeline", "platform adapter background task", "session lifecycle management", "commandrun"]
timestamp: 2026-09-24T09:50:45.844483+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A terminal grep searched gateway Python files for process_message/_process_message usage, excluding tests. The search surfaced the central background message-processing flow in base.py, platform-specific overrides in yuanbao.py and weixin.py, a DM gating helper in WhatsApp adapters, and follow-up-acknowledgment logic in run_turn_followup_ack.py, mapping where inbound messages are dispatched across platform adapters.

## Facts
- Base platform adapter defines _process_message_background at gateway/platforms/base.py:4398 and spawns it as an asyncio task at line 3838
- yuanbao.py overrides _process_message_background at line 2732 and calls super()._process_message_background at line 2737
- weixin.py defines _process_message_safe at line 859 and _process_message at line 865, invoked via asyncio.create_task at line 830
- whatsapp_common.py defines _should_process_message at line 247; whatsapp_cloud.py references it at line 982
- gateway/run_turn_followup_ack.py discusses TurnRunner._run_agent_queued_followup vs BasePlatformAdapter._process_message_background
- Comment in base.py line 4398 notes _process_message_background manages session lifecycle and cleanup

## Concepts
- message processing pipeline
- platform adapter background task
- session lifecycle management

## Files
- `gateway/platforms/base.py`
- `gateway/platforms/yuanbao.py`
- `gateway/platforms/weixin.py`
- `gateway/platforms/whatsapp_common.py`
- `gateway/platforms/whatsapp_cloud.py`
- `gateway/run_turn_followup_ack.py`

_Importance: 5 · Confidence: 1_
