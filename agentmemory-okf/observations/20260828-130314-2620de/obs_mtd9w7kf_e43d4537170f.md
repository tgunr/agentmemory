---
type: discovery
title: Investigate projects.py registry selection logic
description: Checking for CSE profile existence and how registry paths are resolved
resource: agentmemory://observation/obs_mtd9w7kf_e43d4537170f
tags: ["registry file resolution", "environment variable configuration", "CLI argument overrides", "Hermes profile management", "discovery"]
timestamp: 2026-08-28T18:16:17.485236+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

The user investigated how the projects management script selects its registry file. It was discovered that the 'cse' profile configuration is missing and the script relies on environment variables or explicit command-line overrides to locate the registry.

## Facts
- The file ~/.hermes/profiles/cse/projects.yaml does not exist.
- projects.py resolves the registry path using a hierarchy: named profile via ~/.hermes/profiles/<name>/projects.yaml, or $HERMES_PROFILE + $HERMES_HOME.
- The registry file can be explicitly overridden via the --file (registry_file_override) argument.
- The logic uses os.environ.get("HERMES_PROFILE") to determine the profile.

## Concepts
- registry file resolution
- environment variable configuration
- CLI argument overrides
- Hermes profile management

## Files
- `~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 5 · Confidence: 1_
