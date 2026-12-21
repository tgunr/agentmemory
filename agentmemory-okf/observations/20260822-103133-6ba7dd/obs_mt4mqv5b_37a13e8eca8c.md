---
type: FileRead
title: Read classify.py prompt-to-MCP classifier script
description: Hermes port of Kilo /classify using on-device fm_router
resource: agentmemory://observation/obs_mt4mqv5b_37a13e8eca8c
tags: ["Python CLI", "MCP server routing", "on-device classifier", "JSON stdin", "token reduction", "Hermes skill", "Kilo /classify", "fileread"]
timestamp: 2026-08-22T17:06:07.533108+00:00
source: agentmemory
session_id: 20260822_103133_6ba7dd
importance: 4
confidence: 1
---
# Summary

The helper routes prompts to an on-device classifier and maps the resulting label to MCP servers to enable. It is useful for reducing token load by activating only relevant servers, but it does not mutate configuration directly.

## Facts
- Python 3 CLI at /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py classifies a prompt and suggests which MCP servers to enable for token reduction.
- It is a Hermes port of the Kilo /classify command and only prints a suggestion; it never edits config.yaml itself, and applying the toggle is a separate agent step after user acceptance per SKILL.md.
- Usage supports a prompt argument, --list to show the label to server map, and --fm to override the fm_router binary path; the prompt is passed verbatim with no shell interpolation.
- LABEL_TO_SERVERS maps redmine to redmine, git to git, desktop-commander to desktop-commander and macos-community, brave-search to brave-search, basic-memory to basic-memory and docmost, context7 to context7, sequential-thinking to sequential-thinking, and apple to apple-mcp and iMCP.
- LABEL_DESCRIPTIONS provides human-readable labels, DEFAULT_LABELS derives from the mapping keys, and CONFIDENCE_WARN is 0.8.
- The default fm_router path is ~/.kilo/bin/fm_router, with fallback candidates ~/.config/kilo/bin/fm_router and ~/.startup/.kilo/bin/fm_router, then the default.
- run_classifier sends JSON containing prompt, labels, and descriptions to fm_router on stdin using subprocess.run with captured output, text mode, and a 30 second timeout, then parses JSON or raises on failure; the read output was truncated after FileNotFoundError handling.

## Concepts
- Python CLI
- MCP server routing
- on-device classifier
- JSON stdin
- token reduction
- Hermes skill
- Kilo /classify

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 4 · Confidence: 1_
