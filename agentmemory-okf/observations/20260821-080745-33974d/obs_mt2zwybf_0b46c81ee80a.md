---
type: file_edit
title: Documented config-edit pitfall in classify SKILL.md
description: Appended a note warning against full YAML re-dumps when editing config.yaml
resource: agentmemory://observation/obs_mt2zwybf_0b46c81ee80a
tags: ["YAML safe_dump pitfall", "config.yaml editing", "hermes config set", "apply_classify.py targeted text editing", "agent skill documentation", "file_edit"]
timestamp: 2026-08-21T13:39:14.228741+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

The agent edited the classify skill documentation to record a learned pitfall about safe YAML edits. This matters because a full re-dump could create misleading diffs and lose comments even when config values are unchanged, so the guidance preserves future edit reliability.

## Facts
- Patch appended a "**Config-edit pitfall (agent):**" section to /Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md after the paragraph about the optimize SKILL.md being canonical and classify/scripts/optimize.py being shared.
- Warning states never rewrite config.yaml with a full YAML re-dump (yaml.safe_dump), because it strips comments and reorders keys, producing a catastrophic-looking diff even when values survive.
- Recommended instead: flip specific enabled: lines (done by apply_classify.py via targeted text editing) or use `hermes config set` for scalar keys, and test stateful writes on a /tmp copy.
- Patch succeeded; linter skipped because no linter exists for .md files.

## Concepts
- YAML safe_dump pitfall
- config.yaml editing
- hermes config set
- apply_classify.py targeted text editing
- agent skill documentation

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md`

_Importance: 5 · Confidence: 1_
