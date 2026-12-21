---
type: CommandRun
title: Dry-run classify script previews disabling 10 agent MCPs
description: Ran apply_classify.py with --enable context7 --dry-run; no config written
resource: agentmemory://observation/obs_mtf3bvil_bdd8cb2a034d
tags: ["agent classification", "MCP server configuration", "dry-run", "Hermes agent memory", "config.yaml", "commandrun"]
timestamp: 2026-08-30T00:48:03.401803+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

The agent classification script was executed in dry-run mode to preview changes to agent/tool enablement. It reported that 10 integrations would be turned off, but since --apply was not passed, no config.yaml was modified. This is useful for reviewing intended MCP/agent settings before applying them.

## Facts
- Command used HERMES_HOME defaulting to $HOME/.hermes and ran ~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py with --enable context7 --dry-run.
- Dry-run planned to disable 10 currently enabled agents: agentmemory, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, redmine, docmost, Homebrew.
- Each listed agent showed enabled=True -> enabled=False in the planned changes.
- Output explicitly stated dry-run only and that --apply must be used to write config.yaml.
- Exit code was 0 with no error.

## Concepts
- agent classification
- MCP server configuration
- dry-run
- Hermes agent memory
- config.yaml

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
