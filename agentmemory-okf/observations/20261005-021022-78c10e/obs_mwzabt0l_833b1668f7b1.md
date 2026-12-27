---
type: Error
title: Skill creation failed: missing YAML frontmatter in SKILL.md
description: recover-broken-python-project skill creation aborted
resource: agentmemory://observation/obs_mwzabt0l_833b1668f7b1
tags: ["skill_manage", "YAML frontmatter", "SKILL.md format", "error"]
timestamp: 2026-11-27T17:58:28.005204+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A skill creation request for "recover-broken-python-project" failed because the SKILL.md content did not begin with YAML frontmatter (---). The batch was aborted and rolled back. The content itself documents recovery steps for a broken Python project (filesystem corruption, 0-byte files, venv rebuild, OSError handling). To retry, the content must be prefixed with a YAML frontmatter block.

## Facts
- tool: skill_manage, action: create, name: recover-broken-python-project, category: software-development
- Error: SKILL.md must start with YAML frontmatter (---). See existing skills for format.
- Batch aborted, all touched skills rolled back; failed_index 0, completed_before_failure 0
- Content provided had no --- frontmatter block before the title

## Concepts
- skill_manage
- YAML frontmatter
- SKILL.md format

## Files
- `recover-broken-python-project/SKILL.md`

_Importance: 4 · Confidence: 1_
