---
type: FileRead
title: Read scan_skill_commands() function in skill_commands.py
description: Lines 424-495+ showing skill command discovery and registration logic
resource: agentmemory://observation/obs_mtaid3kh_14f5655583d9
tags: ["skill command scanning", "skill registration", "frontmatter parsing", "command deduplication", "fileread"]
timestamp: 2026-08-26T19:50:03.845664+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 3
confidence: 1
---
# Summary

Read the scan_skill_commands() function from /Users/davec/.hermes/hermes-agent/agent/skill_commands.py. This function discovers skill commands by scanning skill directories, parsing frontmatter, validating platform/environment compatibility, deduplicating by name, and building a command-to-skill mapping. The local-then-publish pattern avoids a concurrency bug where overlapping scans could produce bogus "already claimed" warnings.

## Facts
- Function scan_skill_commands() scans ~/.hermes/skills/ and returns Dict mapping "/skill-name" to {name, description, skill_md_path, skill_dir}
- Uses globals _skill_commands, _skill_commands_platform, _skill_commands_home
- Builds local map and publishes once at end to avoid partial results visible to overlapping scans (bug #74574)
- Scan order: project dirs (highest precedence), then local SKILLS_DIR, then external dirs
- Skips directories matching .git, .github, .hub, .archive
- Filters by platform compatibility and environment relevance before processing
- Deduplicates by skill name and respects disabled skills config
- Normalizes skill names to hyphen-separated slugs, stripping non-alnum chars
- Imports from tools.skills_tool, agent.skill_utils, and hermes_cli.commands

## Concepts
- skill command scanning
- skill registration
- frontmatter parsing
- command deduplication

## Files
- `/Users/davec/.hermes/hermes-agent/agent/skill_commands.py`

_Importance: 3 · Confidence: 1_
