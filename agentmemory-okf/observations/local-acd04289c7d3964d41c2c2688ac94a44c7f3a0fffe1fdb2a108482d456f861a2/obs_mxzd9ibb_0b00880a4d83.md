---
type: discovery
title: Viewed classify skill definition via skill_view
description: Post-tool output showing the classify skill content and procedure
resource: agentmemory://observation/obs_mxzd9ibb_0b00880a4d83
tags: ["MCP server classification", "on-device FM router", "suggest-only configuration", "token reduction", "apply_classify.py", "classify.py", "discovery"]
timestamp: 2026-12-23T00:00:22.007893+00:00
source: agentmemory
session_id: local-acd04289c7d3964d41c2c2688ac94a44c7f3a0fffe1fdb2a108482d456f861a2
importance: 5
confidence: 1
---
# Summary

The agent retrieved the `classify` skill definition via `skill_view`. The skill classifies user prompts using the on-device FM router (`fm_router` from Kilo) and suggests a minimal MCP server set for token reduction, operating strictly as suggest-only until the user accepts via `/apply`. It stores suggestions in `~/.hermes/.optimize_last.json` and relies on `classify.py`/`apply_classify.py` under `~/.hermes/skills/autonomous-ai-agents/classify/scripts/`, with explicit `/usr/bin/python3` required due to PyYAML availability.

## Facts
- Skill name: classify; purpose: classify prompts with on-device FM and suggest minimal MCP servers to cut token usage
- SUGGEST-only — never edits config.yaml on its own; user must accept via `/apply` or explicit yes
- Hermes port of Kilo `/classify` command (`~/.config/kilo/command/classify.md`); reuses `fm_router` binary from Kilo install
- Uses `/usr/bin/python3` explicitly — bare `python3` resolves to Hermes toolchain without PyYAML and breaks `apply_classify.py`
- Saves prompt + servers to `~/.hermes/.optimize_last.json` (shared with `/optimize`); `model_actionable` is false so `/apply` won't switch models
- Scripts: `classify.py` and `apply_classify.py` in `~/.hermes/skills/autonomous-ai-agents/classify/scripts/`
- `apply_classify.py` uses `--enable` only (named servers → true, all others → false); no `--disable` flag; `--apply` rewrites live config.yaml
- Always dry-run before `--apply`; after writing, user must toggle MCP off/on in settings

## Concepts
- MCP server classification
- on-device FM router
- suggest-only configuration
- token reduction
- apply_classify.py
- classify.py

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.hermes/.optimize_last.json`
- `~/.config/kilo/command/classify.md`

_Importance: 5 · Confidence: 1_
