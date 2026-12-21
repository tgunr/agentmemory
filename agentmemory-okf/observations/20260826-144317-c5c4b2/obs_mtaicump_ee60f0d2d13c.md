---
type: CommandRun
title: Searched skill_commands.py for command derivation functions
description: Python script scanned file for scan_skill_commands, get_skill_commands, frontmatter, slug references
resource: agentmemory://observation/obs_mtaicump_ee60f0d2d13c
tags: ["skill command derivation", "frontmatter parsing", "slug-based command naming", "commandrun"]
timestamp: 2026-08-26T19:49:52.268745+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 3
confidence: 1
---
# Summary

A Python script searched skill_commands.py to determine how commands are derived from skills. The file contains no scan_skill_commands, get_skill_commands, or _scan function definitions, but does reference command, slug, and frontmatter, indicating command derivation likely relies on frontmatter and slug fields rather than a dedicated scanning function.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/agent/skill_commands.py
- def scan_skill_commands: not found (idx=-1)
- def get_skill_commands: not found (idx=-1)
- def _scan: not found (idx=-1)
- command: found at index 16
- frontmatter: found at index 11712
- slug: found at index 1051

## Concepts
- skill command derivation
- frontmatter parsing
- slug-based command naming

## Files
- `/Users/davec/.hermes/hermes-agent/agent/skill_commands.py`

_Importance: 3 · Confidence: 1_
