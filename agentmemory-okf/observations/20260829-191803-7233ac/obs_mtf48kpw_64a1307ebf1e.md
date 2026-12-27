---
type: CommandRun
title: apply_classify.py disabled MCP servers lacking API keys
description: Ran against /tmp/fakehome/config.yaml to enable context7 and flip other servers to disabled
resource: agentmemory://observation/obs_mtf48kpw_64a1307ebf1e
tags: ["MCP server configuration", "apply_classify.py", "Hermes MCP", "config.yaml", "commandrun"]
timestamp: 2026-08-30T01:13:29.055930+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

The user created a temporary Hermes config with four MCP servers and ran apply_classify.py to enable context7. The script disabled canva, desktop-commander, and agentmemory (presumably servers without valid API keys), writing the change to config.yaml; only agentmemory's enabled flag was actually flipped to False in the final file.

## Facts
- Config created with 4 MCP servers: context7, canva, desktop-commander, agentmemory
- Dry run planned: canva enabled=True->False, desktop-commander True->False, agentmemory True->False
- Apply wrote /tmp/fakehome/config.yaml reporting 1 server flag flipped
- Verified result: context7 enabled=None, canva enabled=None, desktop-commander enabled=None, agentmemory enabled=False
- Command exit code 0, auto-approved despite config overwrite via redirection

## Concepts
- MCP server configuration
- apply_classify.py
- Hermes MCP
- config.yaml

## Files
- `/tmp/fakehome/config.yaml`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_
