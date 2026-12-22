---
type: Search
title: Searched for bluebubbles references in Hermes config
description: search_files tool ran against /Users/davec/.hermes with pattern "bluebubbles"
resource: agentmemory://observation/obs_mtbkzxsp_23c4726f6169
tags: ["bluebubbles", "iMessage gateway", "Hermes platform configuration", "message delivery", "search"]
timestamp: 2026-08-27T13:51:34.870448+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

A file search for "bluebubbles" across the Hermes configuration directory found 222 matches spread across config files, skill documentation, shell scripts, and reference materials. The results reveal bluebubbles is an iMessage-related platform/delivery channel in Hermes, configured as disabled in config.yaml, listed as a conversation source, and tied to a gateway service with its own authorization and delivery error handling. Results were truncated, indicating additional matches exist beyond what was returned.

## Facts
- Search returned 222 total matches, results truncated
- config.yaml line 1135-1136: bluebubbles platform enabled: false
- conversation-archive-storage.md line 9: sessions table source column includes bluebubbles as a source value
- check-skill-portability.sh line 10: bluebubbles listed in HERMES_ONLY_TOOLS pattern
- hermes-cron-troubleshooting SKILL.md references bluebubbles-gateway for delivery errors (Errno 48 port collision, HTTP 000)
- bluebubbles-authorization.md documents gateway WARNING for unauthorized user on bluebubbles
- hermes-conversation-export SKILL.md line 97: nightly cron delivers status to bluebubbles

## Concepts
- bluebubbles
- iMessage gateway
- Hermes platform configuration
- message delivery

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/skills/productivity/hermes-conversation-export/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/conversation-archive/references/conversation-archive-storage.md`
- `/Users/davec/.hermes/scripts/check-skill-portability.sh`
- `/Users/davec/.hermes/skills/devops/hermes-cron-troubleshooting/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-agent/references/bluebubbles-authorization.md`

_Importance: 5 · Confidence: 1_
