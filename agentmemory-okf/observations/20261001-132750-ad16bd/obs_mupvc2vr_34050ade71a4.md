---
type: CommandRun
title: Hermes kanban log shows repeated custom provider connection failures
description: Read first 70 lines of t_5054147f.log via terminal
resource: agentmemory://observation/obs_mupvc2vr_34050ade71a4
tags: ["LLM provider retry", "API connection error", "Hermes agent", "kanban task logging", "commandrun"]
timestamp: 2026-10-01T18:29:26.293032+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

A terminal command read the head of a Hermes kanban task log, exposing that the custom LLM provider repeatedly failed with connection errors. Automatic recovery exhausted 5 cycles and subsequent 3-attempt retries also failed, causing the agent to abort. Resume commands are logged for later recovery, and a backup provider fallback is recommended.

## Facts
- Command: sed -n '1,70p' ~/.hermes/kanban/logs/t_5054147f.log | tr -d '\r'
- Log path: ~/.hermes/kanban/logs/t_5054147f.log
- Query: work kanban task t_5054147f
- Warning: Unknown toolsets: messaging
- Provider "custom" threw APIConnectionError; automatic recovery aborted on interrupt during cycle 1/5
- Five automatic recovery cycles (17s, 34s, 71s, 67s, 61s) all timed out waiting for provider
- Multiple 3-attempt retry cycles all failed with Connection error
- Final error: custom didn't respond in time on any of 3 attempts
- Resume commands: hermes --resume 20261001_123232_22677b -p develop; hermes -c "Implement PNG, SVG, and DXF classification support #2" -p develop
- Suggested mitigation: add backup provider with hermes fallback add

## Concepts
- LLM provider retry
- API connection error
- Hermes agent
- kanban task logging

## Files
- `~/.hermes/kanban/logs/t_5054147f.log`

_Importance: 5 · Confidence: 1_
