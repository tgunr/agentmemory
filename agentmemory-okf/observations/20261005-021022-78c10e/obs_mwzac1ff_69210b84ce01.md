---
type: Error
title: Skill creation failed: description exceeds 60-char limit
description: skill_manage create on 'recover-broken-python-project' aborted
resource: agentmemory://observation/obs_mwzac1ff_69210b84ce01
tags: ["skill description length constraint", "filesystem corruption recovery", "OSError handling", "error"]
timestamp: 2026-11-27T17:58:38.907162+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A skill_manage create call for 'recover-broken-python-project' failed because its description was 87 characters, exceeding the 60-character skill index limit. The batch was aborted and rolled back. The skill body itself contained useful recovery procedures for filesystem corruption and server crash scenarios that were not persisted.

## Facts
- Tool: skill_manage, action: create, skill name: recover-broken-python-project, category: software-development
- Error: description is 87 chars; must fit 60-char skill index (one sentence, trigger first, ends with period, no category name repeat)
- Description used: "Use when a Python project has corrupted source files or a server crashes on file reads." (87 chars)
- Batch aborted, all touched skills rolled back; failed_index 0, completed_before_failure 0
- Skill body contained rules: check files with wc -l/head after corruption, restore 0-byte files via git HEAD, rebuild venv with uv sync + uv pip install -e ., catch OSError in file reads returning empty fallback, stat() success != readability on APFS

## Concepts
- skill description length constraint
- filesystem corruption recovery
- OSError handling

_Importance: 4 · Confidence: 1_
