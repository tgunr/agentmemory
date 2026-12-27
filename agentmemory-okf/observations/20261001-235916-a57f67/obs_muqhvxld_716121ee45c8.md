---
type: CommandRun
title: MCP schema overhead measured at ~31k tokens/request
description: Prompt-cost diagnostic script reported MCP schema token usage and context accounting
resource: agentmemory://observation/obs_muqhvxld_716121ee45c8
tags: ["MCP tool schema overhead", "prompt cost measurement", "token accounting", "LLM context usage", "Python diagnostic script", "commandrun"]
timestamp: 2026-10-02T05:00:44.111035+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

A Python prompt-cost diagnostic measured MCP tool schema overhead and found ~31,311 tokens/request across 242 tools, dwarfing a 7,347-token measured average input. Skills and memory injection add ~1,478 tokens, while the non-MCP remainder is negative because schema cost alone exceeds the measured total. This matters for context and cost optimization in the agent runtime.

## Facts
- Ran python3 /tmp/hermes-verify-promptcost.py with exit code 0.
- MCP tool schema overhead per request totals ~31,311 tokens across 242 tools, led by redmine 90 tools ~12,649 tok and agentmemory 53 tools ~6,876 tok.
- Other MCP entries: browser-tools 14 tools ~2,649 tok; iMCP 21 ~2,441; Homebrew 18 ~1,459; docmost 11 ~1,249; apple-mcp 8 ~973; desktop-commander 6 ~973; git 7 ~719; context7 6 ~568; cloudflare 3 ~405; brave-search 2 ~162; macos-community 2 ~135; sequential-thinking 1 ~54.
- Skills inventory: 187 SKILL.md files on disk; memory+user profile injection is ~1,478 tokens/request.
- Reality check: measured input tokens/message (3-day avg) is 7,347; MCP schemas are ~31,311 of that (426%); non-MCP remainder (sysprompt+skills+memory+history) is ~-23,963, indicating MCP schema cost exceeds the measured input.

## Concepts
- MCP tool schema overhead
- prompt cost measurement
- token accounting
- LLM context usage
- Python diagnostic script

## Files
- `/tmp/hermes-verify-promptcost.py`

_Importance: 5 · Confidence: 1_
