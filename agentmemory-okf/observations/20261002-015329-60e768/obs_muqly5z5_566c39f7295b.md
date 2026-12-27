---
type: Search
title: Search classify SKILL.md for classifier and apply script usage
description: Pattern python|apply_classify|classify\.py in SKILL.md returned 38 matches with context lines
resource: agentmemory://observation/obs_muqly5z5_566c39f7295b
tags: ["MCP server classification", "autonomous AI agents skill", "config.yaml MCP toggles", "apply_classify.py", "yaml.safe_dump pitfalls", "model routing with router.py", "skill maintenance label mapping", "search"]
timestamp: 2026-10-02T06:54:26.750777+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 6
confidence: 1
---
# Summary

A search of the autonomous AI agents classify skill documentation surfaced the full workflow for running on-device MCP classification, reviewing the suggestion, and applying server toggles. It also documented critical maintenance rules for keeping label-to-server tables synchronized and warnings about unsafe YAML rewrites. This matters because mishandling the apply step can silently miss MCP servers or create misleading config diffs.

## Facts
- The classifier is invoked as `python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "<prompt>"` and prints the classified label, confidence, and suggested server set; it also saves prompt + servers to `get_hermes_home()/.optimize_last.json`, the same store as `/optimize` (MCP-only: model_actionable false).
- Accepting a suggestion runs `/apply` → `optimize.py --apply-last`; `modify` requires `apply_classify.py --enable ... --apply`, with a dry-run first (`--enable apple-mcp iMCP --dry-run`) before the real apply.
- Maintenance rule: adding or renaming an MCP server in config.yaml requires updating the label→server table in TWO places — `LABEL_TO_SERVERS` in scripts/classify.py (plus `DEFAULT_LABELS`/`LABEL_DESCRIPTIONS` for new labels) and the matching table in Kilo's command file — otherwise classification silently misses it.
- `/optimize` is a separate skill (autonomous-ai-agents/optimize/) that runs model routing (router.py) and MCP classification (classify.py) in one pass and prints a unified suggestion; on `--apply` it flips `mcp_servers` `enabled:` flags via apply_classify.py (writes LIVE config.yaml, stateful, gated behind accept) and emits the `/model <provider/model>` command.
- Caution: a yaml.safe_dump re-dump strips comments and reorders keys, producing a catastrophic-looking diff even when values survive; only flip specific `enabled:` lines via targeted text editing or use `hermes config set` for scalar keys, and test stateful writes on a /tmp copy.

## Concepts
- MCP server classification
- autonomous AI agents skill
- config.yaml MCP toggles
- apply_classify.py
- yaml.safe_dump pitfalls
- model routing with router.py
- skill maintenance label mapping

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 6 · Confidence: 1_
