---
type: CommandRun
title: Grep for get_hermes_home implementation in Hermes constants
description: Searched ~/.hermes/hermes-agent for Hermes home directory resolution logic
resource: agentmemory://observation/obs_mxyhd9j5_e8515cd4e7a3
tags: ["Hermes home directory resolution", "platform-specific file paths", "environment variable configuration", "commandrun"]
timestamp: 2026-12-22T09:07:29.537501+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 5
confidence: 1
---
# Summary

A terminal grep searched the Hermes agent codebase for the get_hermes_home function definition and surrounding context. The output from hermes_constants.py reveals a layered home directory resolution system that checks context-local overrides, environment variables, and platform-specific defaults, with Windows and POSIX paths handled separately. This matters because it defines where Hermes stores its data directory across environments and bootstrapping constraints.

## Facts
- Executed: grep -rn "def get_hermes_home" -A 40 --include=*.py . | head -60
- Working directory: ~/.hermes/hermes-agent
- Target file: ./hermes_constants.py
- get_hermes_home defined at line 249: resolution order is context-local override → HERMES_HOME env var → platform default
- get_hermes_home_override reads from sys.modules["hermes_scope"].current_state().home
- Windows default: LOCALAPPDATA/hermes or ~/AppData/Local/hermes plus HERMES_DATA_DIR_SUFFIX
- POSIX default: ~/.hermes plus HERMES_DATA_DIR_SUFFIX
- _account_home uses pwd.getpwuid(os.getuid()).pw_dir, falling back to get_real_home()

## Concepts
- Hermes home directory resolution
- platform-specific file paths
- environment variable configuration

## Files
- `~/.hermes/hermes-agent/hermes_constants.py`

_Importance: 5 · Confidence: 1_
