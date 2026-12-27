---
type: file_edit
title: Expanded optimize skill docs with apply modes and pitfalls
description: Patched /Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md Options and Pitfalls sections
resource: agentmemory://observation/obs_mtfzn5fo_76ed79e6d2af
tags: ["MCP server configuration", "Hermes skill documentation", "apply_classify.py", "Ollama cold-start latency", "slash command dispatch timeout", "profile config resolution", "file_edit"]
timestamp: 2026-08-30T15:52:37.185672+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

The optimize skill documentation was updated to document three apply modes (--apply, --apply-last, --last) and to record operational pitfalls for running the workflow. The pitfalls cover permanent agentmemory pinning, active-profile config targets, broad mcp_servers replacement behavior, and cold Ollama startup latency versus the gateway dispatch timeout. This matters because following the docs incorrectly leads to settings appearing applied while the desktop panel shows no change or to servers being unexpectedly disabled.

## Facts
- Updated the Options section: --apply now described as classify + write MCP flags + print /model command (default dry-run).
- Added --apply-last to apply the saved suggestion from the last /optimize run by re-running apply_classify.py against the active-profile config; intended for use from the chat slash box after a suggestion is shown.
- Added --last to show the saved prompt + suggestion without applying.
- Added Pitfalls: do not re-implement apply/ask in the skill body since optimize.py already saves, shows, and asks.
- agentmemory is permanent: preserve PERMANENT_SERVERS = {"agentmemory"} if editing apply_classify.py so an apply can never disable it.
- Must target the active-profile config (profiles/<active>/config.yaml), not ~/.hermes/config.yaml; the desktop MCP panel reads the profile config, so a write to the root path appears to do nothing.
- A normal apply flips the whole mcp_servers set, disabling non-suggested servers such as context7 unless pinned; only agentmemory is auto-pinned.
- Cold Ollama load makes /optimize take ≈27s; the gateway command.dispatch handler has a 120s cap, so a cold run fits but should not be assumed instant; see hermes-slash-command-dispatch for timeout/quote pitfalls.

## Concepts
- MCP server configuration
- Hermes skill documentation
- apply_classify.py
- Ollama cold-start latency
- slash command dispatch timeout
- profile config resolution

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`

_Importance: 5 · Confidence: 1_
