---
type: CommandRun
title: Investigate skill file structure and symlinks
description: Checking relationship between global skills and profile-specific skills
resource: agentmemory://observation/obs_mtd8ew99_6227c8ab5eb9
tags: ["symlink investigation", "skill profiles", "Python command implementation", "commandrun"]
timestamp: 2026-08-28T17:34:50.058687+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 5
confidence: 1
---
# Summary

The user is debugging whether the 'cc' profile's productivity skills are symlinked to the global skill repository. Initial checks show the global file exists but lacks the expected 'cmd_use' command implementation.

## Facts
- Global skill file exists at ~/.hermes/skills/productivity/projects/scripts/projects.py
- The profile skill directory ~/.hermes/profiles/cc/skills/productivity/projects does not appear to be a direct symlink to the global file based on ls output
- The global projects.py file does not contain a "def cmd_use" definition

## Concepts
- symlink investigation
- skill profiles
- Python command implementation

## Files
- `~/.hermes/skills/productivity/projects/scripts/projects.py`
- `~/.hermes/profiles/cc/skills/productivity/projects`

_Importance: 5 · Confidence: 1_
