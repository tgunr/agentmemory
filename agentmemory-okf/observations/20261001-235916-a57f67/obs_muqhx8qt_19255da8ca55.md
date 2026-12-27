---
type: CommandRun
title: Interactive prompt token overhead analysis
description: Ran /tmp/hermes-verify-inter.py to profile context token costs across 40 interactive requests
resource: agentmemory://observation/obs_muqhx8qt_19255da8ca55
tags: ["prompt token analysis", "context overhead", "system prompt sections", "skills documentation", "tool schemas", "Hermes Agent", "commandrun"]
timestamp: 2026-10-02T05:01:45.219276+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

A verification script profiled token usage across 40 interactive requests and found that roughly 64% of every prompt is fixed overhead from the system prompt and tool schemas, dominated by skills documentation. This highlights where context budget and prompt design can be optimized for efficiency.

## Facts
- Dumps by platform prefix: '?' = 108, 'cron' = 37; interactive dumps total 108.
- 40 interactive requests, average per request: role_system ~11,417 tok, tools ~22,542 tok, role_user ~774 tok, role_assistant ~4,790 tok, other roles ~13,387 tok, total ~52,910 tok.
- Fixed overhead (system + schemas) is ~33,958 tok, about 64% of every request.
- Fattest system-prompt sections by average tokens: '## Skills (mandatory)' 4,667; '## Skills' 1,610; '# Parallel tool calls' 656; '# Execution discipline' 626; '## Hermes Agent Persona' 419; '## Mid-turn user steering' 400; '## AI Coding Assistance Notes' 251; '# Finishing the job' 214; '## Verify → escalate ladder (background-first, NOT backgroun' 208; '## Typed browser page rung' 161; '## Skill Safety Rule' 123; '## When something is broken' 123; '## Project Structure' 99; '# Tool-use enforcement' 97; '## Preferred workflow' 95; '### 4. Goal-Driven Execution' 93; '### 3. Surgical Changes' 91; '## Behavioral Guidelines (Karpathy)' 70.

## Concepts
- prompt token analysis
- context overhead
- system prompt sections
- skills documentation
- tool schemas
- Hermes Agent

## Files
- `/tmp/hermes-verify-inter.py`

_Importance: 5 · Confidence: 1_
