---
type: CommandRun
title: Read skill_commands.py scan_skill_commands function
description: Viewed lines 424-555 of agent/skill_commands.py via sed
resource: agentmemory://observation/obs_mt4e09ud_a71c13d6d8eb
tags: ["skill command scanning", "skill frontmatter parsing", "skill discovery", "Telegram command slug normalization", "スキルコマンドスキャン", "commandrun"]
timestamp: 2026-08-22T13:01:29.936683+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

A terminal command read lines 424-555 of agent/skill_commands.py, revealing the scan_skill_commands() function that discovers and indexes skill commands from skill directories. The code handles platform/environment filtering, disabled skills, deduplication by name, and slug normalization for Telegram command compatibility, with a noted fix for a race condition (bug #74574) where partial scan results were prematurely visible globally.

## Facts
- Function scan_skill_commands() scans ~/.hermes/skills/ and returns Dict mapping "/skill-name" to {name, description, skill_md_path, skill_dir}
- Scan order: project dirs first (highest precedence), then local SKILLS_DIR, then external dirs
- Skips paths containing .git, .github, .hub, or .archive
- Filters by platform compatibility and environment match (kanban/docker/s6) before adding
- Respects disabled skills list from config
- Normalizes skill names to hyphen-separated slugs, stripping non-alnum chars for valid Telegram command names downstream
- Comment references bug #74574: partial scan results published to global caused bogus "already claimed" warnings on overlapping scans
- Uses local commands dict and publishes once at end to avoid race conditions between overlapping scans

## Concepts
- skill command scanning
- skill frontmatter parsing
- skill discovery
- Telegram command slug normalization
- スキルコマンドスキャン

## Files
- `agent/skill_commands.py`

_Importance: 5 · Confidence: 1_
