---
type: FileRead
title: Viewed "classify" skill definition
description: Skill for classifying prompts to suggest MCP servers for token reduction
resource: agentmemory://observation/obs_my44q8ca_c5934a5248ac
tags: ["MCP server trimming", "on-device FM classifier", "token reduction", "fileread"]
timestamp: 2026-12-26T08:00:16.570858+00:00
source: agentmemory
session_id: local-651e0c6b7c16f5b5e8ca2a56e683fc1a617aac75761124529c46ed8ff6fbe232
importance: 3
confidence: 1
---
# Summary

The skill_view tool retrieved the "classify" skill definition, which describes a SUGGEST-only workflow: classify a prompt with the on-device FM router, map to a minimal MCP server set, save to .optimize_last.json, and require explicit /apply acceptance before modifying config.yaml.

## Facts
- skill_view returned the full "classify" skill (v1.0.0) from autonomous-ai-agents/classify
- Skill classifies prompts with on-device FM router (fm_router binary from Kilo) and maps label to minimal MCP server set
- SUGGEST-ONLY: never edits config.yaml; saves suggestion to ~/.hermes/.optimize_last.json
- User accepts via /apply (preview /apply-show); modify path uses apply_classify.py --enable ... --apply
- Uses /usr/bin/python3 explicitly (Hermes toolchain python lacks PyYAML)
- model_actionable is false (MCP-only, no model switching)

## Concepts
- MCP server trimming
- on-device FM classifier
- token reduction

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 3 · Confidence: 1_
