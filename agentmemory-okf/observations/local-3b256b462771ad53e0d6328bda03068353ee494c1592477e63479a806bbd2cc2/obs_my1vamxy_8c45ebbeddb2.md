---
type: Observation
title: Loaded classify skill for MCP suggestions
description: Skill view for /classify prompt classification and MCP server selection
resource: agentmemory://observation/obs_my1vamxy_8c45ebbeddb2
tags: ["classify skill", "MCP server selection", "token reduction", "on-device FM routing", "Hermes skills", "config.yaml apply workflow", "observation"]
timestamp: 2026-12-24T18:00:40.102790+00:00
source: agentmemory
session_id: local-3b256b462771ad53e0d6328bda03068353ee494c1592477e63479a806bbd2cc2
importance: 4
confidence: 1
---
# Summary

The agent viewed the classify skill, which defines a safe token-reduction workflow for suggesting minimal MCP server sets. The key constraint is that suggestions must not be applied automatically; the user must accept /apply after review.

## Facts
- The classify skill is SUGGEST-only: it never edits config.yaml by itself and applies only after the user accepts via /apply or an explicit yes.
- /classify classifies a prompt with the on-device FM router fm_router, prints a label, confidence, and a minimal suggested MCP server set.
- The classifier is run with /usr/bin/python3 explicitly because bare python3 resolves to the Hermes toolchain, which lacks PyYAML and breaks apply_classify.py.
- The skill saves the prompt and suggested servers to ~/.hermes/.optimize_last.json, the same store used by /optimize; model_actionable is false for MCP-only suggestions so /apply will not switch models.
- /apply can be previewed with /apply-show; for a classify save it maps to optimize.py --apply-last and toggles MCP servers only.
- For a modify path, apply_classify.py --enable named_servers --apply enables those servers and sets all other servers false; --enable is the only toggle flag and there is no --disable.
- Always dry-run the apply script before --apply because --apply rewrites the live config.yaml; if fm_router is missing, the script reports that Kilo must be installed for the on-device classifier.
- Skill scripts are under ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py and apply_classify.py; the skill is ported from the Kilo command at ~/.config/kilo/command/classify.md.

## Concepts
- classify skill
- MCP server selection
- token reduction
- on-device FM routing
- Hermes skills
- config.yaml apply workflow

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.hermes/.optimize_last.json`
- `~/.config/kilo/command/classify.md`

_Importance: 4 · Confidence: 1_
