---
type: file_write
title: Created MCP prompt-overhead measurement script
description: Writes a Python script estimating per-request token overhead from MCP schemas, skills, and memory
resource: agentmemory://observation/obs_muqhvuu9_dad6540de305
tags: ["MCP tool schemas", "prompt token overhead", "JSON schema token estimation", "system prompt cost analysis", "skills and memory file discovery", "file_write"]
timestamp: 2026-10-02T05:00:40.542973+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

Created a Python script to estimate how much per-request prompt budget MCP tool schemas consume and compare that with measured input-token usage. It combines hardcoded tool counts and schema sizes with disk checks for skills and memory files, producing a breakdown of MCP overhead versus the remaining prompt cost.

## Facts
- Created /tmp/hermes-verify-promptcost.py; resolved path is /private/tmp/hermes-verify-promptcost.py, 2071 bytes, lint status ok, verified true.
- Script estimates token cost as schema characters divided by 3.7 for OpenAI-style JSON schemas.
- Tool family counts are redmine 90, agentmemory 53, iMCP 21, Homebrew 18, browser-tools 14, docmost 11, apple-mcp 8, git 7, context7 6, desktop-commander 6, cloudflare 3, brave-search 2, macos-community 2, sequential-thinking 1.
- Average schema sizes in chars are redmine 520, agentmemory 480, iMCP 430, Homebrew 300, browser-tools 700, docmost 420, apple-mcp 450, git 380, context7 350, desktop-commander 600, cloudflare 500, brave-search 300, macos-community 250, sequential-thinking 200.
- It counts SKILL.md files under ~/.hermes/skills/**/SKILL.md and estimates ~/.hermes/memories/MEMORY.md plus USER.md injection in tokens using the same chars/3.7 approximation.
- Reality check uses 28,919,702 input tokens across 3,936 messages to compute measured input tokens per message and the MCP schema share of that total.

## Concepts
- MCP tool schemas
- prompt token overhead
- JSON schema token estimation
- system prompt cost analysis
- skills and memory file discovery

## Files
- `/tmp/hermes-verify-promptcost.py`
- `/private/tmp/hermes-verify-promptcost.py`

_Importance: 5 · Confidence: 1_
