---
type: CommandRun
title: Tool schema token usage audit for 40 requests
description: Ran /tmp/hermes-verify-fam.py to measure per-request token overhead of tool schemas in interactive sessions.
resource: agentmemory://observation/obs_muqhxqh6_39099bd593c6
tags: ["token usage analysis", "tool schema overhead", "deferred MCP catalog", "context budget", "agent tool schemas", "commandrun"]
timestamp: 2026-10-02T05:02:08.200279+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

The terminal command ran a Python verification script across 40 interactive requests and produced a token-usage breakdown of tool schemas. It shows tool_search plus several MCP, delegation, skill, and computer-use families dominate schema overhead. This matters for context budgeting and deferred-tool design.

## Facts
- The command used python3 /tmp/hermes-verify-fam.py and processed n=40 interactive requests.
- Top 12 tool schemas by average tokens/request: tool_search 2,896; cronjob 1,909; computer_use 1,686; delegate_task 1,467; session_search 1,383; terminal 1,131; skill_manage 1,083; memory 876; clarify 838; browser_exec 792; execute_code 757; search_files 522.
- The tool_search description alone is about 2,772 tokens/request, identified as the deferred MCP catalog listing 80 native tools.
- Family averages: kanban_* about 1,027; bfl_flux3_* about 1,387; desktop_ui/* about 897; browser_vault_* about 184; memory about 876; delegation about 1,532; skills about 1,426; everything else about 15,259 tokens/request.
- Total schema tokens measured at about 22,523 per request.

## Concepts
- token usage analysis
- tool schema overhead
- deferred MCP catalog
- context budget
- agent tool schemas

## Files
- `/tmp/hermes-verify-fam.py`

_Importance: 4 · Confidence: 1_
