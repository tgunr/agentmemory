---
type: file_edit
title: Add apple-mcp to permanent servers allowlist
description: Patch applied to apply_classify.py to protect apple-mcp from /optimize disables
resource: agentmemory://observation/obs_muuwu02z_82ea3fb4e5ac
tags: ["server allowlist", "permanent servers", "MCP server configuration", "/optimize apply", "file_edit"]
timestamp: 2026-10-05T07:10:12.966426+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

A patch added apple-mcp to the PERMANENT_SERVERS set in apply_classify.py to prevent it from being disabled by low-confidence /optimize applies. The comment block was expanded to document the rationale and note iMCP as the next candidate to pin. The edit passed lint.

## Facts
- PERMANENT_SERVERS changed from {"agentmemory"} to {"agentmemory", "apple-mcp"}
- apple-mcp added 2026-10-05 because /optimize apply at 0.60 confidence would have disabled it along with ~14 other working servers
- iMCP deliberately NOT pinned; noted as next candidate if actively used
- Protection applies to both /classify and /optimize applies sharing this script
- Lint status: ok

## Concepts
- server allowlist
- permanent servers
- MCP server configuration
- /optimize apply

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_
