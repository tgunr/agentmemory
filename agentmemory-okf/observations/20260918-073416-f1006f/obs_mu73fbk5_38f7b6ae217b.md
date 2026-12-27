---
type: CommandRun
title: Inspect curator ledger for affinity/agentmemory entries
description: Grepped ~/.hermes/skills/.curator_ledger.jsonl and counted lines
resource: agentmemory://observation/obs_mu73fbk5_38f7b6ae217b
tags: ["curator ledger", "mcp-troubleshooting skill", "agentmemory data disconnection", "commandrun"]
timestamp: 2026-09-18T15:08:17.088158+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 3
confidence: 1
---
# Summary

Ran a grep over the curator ledger for affinity/agentmemory-related entries and tailed the last 20 matches. The only visible match was a curator patch of the mcp-troubleshooting skill whose SKILL.md changed while its reference files stayed identical. Output truncation prevented seeing the full ledger line count.

## Facts
- Ledger path: ~/.hermes/skills/.curator_ledger.jsonl
- Matched entry id 2c39bb6c7584, ts 2026-08-30T01:27:48.175013+00:00
- Actor curator performed action patch on skill mcp-troubleshooting
- Session id 20260829_191803_7233ac
- SKILL.md hash changed from 1284d49c... to 3af10700...; all reference file hashes unchanged
- Command output was truncated; line count not visible in captured output

## Concepts
- curator ledger
- mcp-troubleshooting skill
- agentmemory data disconnection

## Files
- `~/.hermes/skills/.curator_ledger.jsonl`
- `/Users/davec/.hermes/skills/mcp/mcp-troubleshooting/SKILL.md`

_Importance: 3 · Confidence: 1_
