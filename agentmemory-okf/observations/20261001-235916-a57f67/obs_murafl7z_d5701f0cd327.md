---
type: CommandRun
title: Token audit of Hermes system prompt and 39 tools
description: Ran token_audit.py in /tmp, showing largest prompt sections and per-tool token cost
resource: agentmemory://observation/obs_murafl7z_d5701f0cd327
tags: ["token audit", "system prompt overhead", "tool schema token cost", "context budget", "Hermes config", "commandrun"]
timestamp: 2026-10-02T18:19:50.444853+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

A diagnostic token audit of the Hermes configuration measured how much of the context budget is consumed by system-prompt sections and tool schemas. The Skills section dominates prompt overhead at roughly 7,021 tokens, while tool_search alone costs 4,380 tokens. This matters because trimming large schemas or the Skills block could free meaningful context for actual task work.

## Facts
- Largest system-prompt section is "## Skills" at 7,021 tokens, followed by "# Hermes Agent Persona" 618, "# Async handoff" 527, "# Parallel tool calls" 485, "# Mid-turn user steering" 214, "# Finishing the job" 214, "# Hermes runtime environment" 115, and "## Skill Safety Rule" 98.
- Audit reports 39 distinct tools in flight; the largest tool schemas are tool_search 4,380 tok, kanban_create 1,505, terminal 1,353, delegate_task 1,300, browser_exec 1,085, skill_manage 1,035, kanban_complete 1,001, memory 980, execute_code 859, kanban_request_review 690, search_files 647, kanban_block 527, clarify 511, kanban_list 433, react_to_message 430.
- Command was executed from /tmp and exited with code 0; output was filtered through sed to show lines 13-40, so tool-call dumps beyond that range were not displayed.

## Concepts
- token audit
- system prompt overhead
- tool schema token cost
- context budget
- Hermes config

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py`

_Importance: 5 · Confidence: 1_
