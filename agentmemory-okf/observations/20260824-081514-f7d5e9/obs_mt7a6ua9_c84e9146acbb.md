---
type: CommandRun
title: skill_manage patch failed: read-before-write required
description: Attempted to patch local-llm-hermes-serving SKILL.md frontmatter without loading current content first
resource: agentmemory://observation/obs_mt7a6ua9_c84e9146acbb
tags: ["skill_manage", "read-before-write", "SKILL.md frontmatter patch", "local-llm-hermes-serving", "commandrun"]
timestamp: 2026-08-24T13:37:56.428915+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

A patch to local-llm-hermes-serving's SKILL.md frontmatter was rejected because the system enforces a read-before-write rule: the current file content must be loaded via skill_view before a patch can be applied. The intended change would add author, license, and a metadata.hermes block with related skills. No file was modified.

## Facts
- Tool: skill_manage, action: patch, skill name: local-llm-hermes-serving
- Operation failed: _read_before_write_required is true
- Error: current SKILL.md content has not been loaded in this review turn
- Required remediation: call skill_view(name) for SKILL.md, then retry the write with returned content
- Intended patch adds author: Hermes Agent, license: MIT, and metadata.hermes.related_skills [turboquant-mlx-run, hermes-config-layering, ollama-management]

## Concepts
- skill_manage
- read-before-write
- SKILL.md frontmatter patch
- local-llm-hermes-serving

## Files
- `local-llm-hermes-serving/SKILL.md`

_Importance: 5 · Confidence: 1_
