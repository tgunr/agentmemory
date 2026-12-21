---
type: FileRead
title: Read classify skill: suggest MCP server trimming via on-device classifier
description: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md v1.0.0
resource: agentmemory://observation/obs_mt4mqv5i_cedd1be053aa
tags: ["MCP server management", "token reduction", "on-device classifier routing", "Hermes Agent skills", "suggest-only approval pattern", "fileread"]
timestamp: 2026-08-22T17:06:07.537746+00:00
source: agentmemory
session_id: 20260822_103133_6ba7dd
importance: 3
confidence: 1
---
# Summary

The agent read the classify skill documentation, which defines a SUGGEST-ONLY workflow for trimming active MCP servers to reduce token usage using the on-device fm_router classifier. The skill maps classifier labels to minimal server sets and only applies changes after explicit user acceptance via apply_classify.py, followed by an MCP reload. Useful as a reference for token-optimization workflows and approval-gated config edits.

## Facts
- Skill "classify" v1.0.0, MIT, author Hermes Agent (ported from Kilo /classify at ~/.config/kilo/command/classify.md); reuses Kilo's on-device fm_router classifier binary as-is.
- Hard rule: SUGGEST ONLY — the skill never edits config.yaml on its own; it prints a suggestion and requires explicit user "yes" before applying (yes / no / modify gate).
- Classification command: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "<prompt>" — prints label, confidence, and suggested server set; errors clearly if fm_router is missing (requires Kilo installed).
- Apply command: python3 .../apply_classify.py --enable apple-mcp iMCP --dry-run, then with --apply after acceptance; it flips only the enabled: flag under mcp_servers:, preserving secrets, command, args, and comments; then run hermes mcp reload to take effect.
- Label to server map: redmine→redmine; git→git; desktop-commander→desktop-commander+macos-community; brave-search→brave-search; basic-memory→basic-memory+docmost; context7→context7; sequential-thinking→sequential-thinking; apple→apple-mcp+iMCP; none→all disabled.
- If confidence < 0.80 append warning "Low confidence — consider enabling all servers instead."; "no" leaves all 18 servers enabled; classifier output key is "server" (the label).
- File content was truncated after line ~86 (ending "basic-memory al"), so remaining notes/pitfalls are not captured.

## Concepts
- MCP server management
- token reduction
- on-device classifier routing
- Hermes Agent skills
- suggest-only approval pattern

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md`

_Importance: 3 · Confidence: 1_
