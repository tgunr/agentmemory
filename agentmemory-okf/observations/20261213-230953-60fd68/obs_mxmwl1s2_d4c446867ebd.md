---
type: CommandRun
title: Disk usage analysis of Hermes profiles
description: Checking size and file counts for ai, cc, and designer profiles
resource: agentmemory://observation/obs_mxmwl1s2_d4c446867ebd
tags: ["disk usage", "profile management", "hermes profiles", "commandrun"]
timestamp: 2026-12-14T06:40:12.866620+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 3
confidence: 1
---
# Summary

The user executed a shell script via Python to inspect the storage footprint of specific Hermes profiles. This helps in understanding the resource consumption and file density of the ai, cc, and designer environments.

## Facts
- Profile 'ai' uses 380K and contains 8 files
- Profile 'cc' uses 380K and contains 8 files
- Profile 'designer' uses 328K and contains 8 files
- Profiles are located in $HOME/.hermes/profiles/

## Concepts
- disk usage
- profile management
- hermes profiles

## Files
- `$HOME/.hermes/profiles/ai`
- `$HOME/.hermes/profiles/cc`
- `$HOME/.hermes/profiles/designer`

_Importance: 3 · Confidence: 1_
