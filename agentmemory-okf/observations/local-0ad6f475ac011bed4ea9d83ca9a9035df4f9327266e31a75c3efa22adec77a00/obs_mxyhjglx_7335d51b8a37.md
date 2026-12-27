---
type: CommandRun
title: Search for project/workdir config in Hermes CLI and desktop settings
description: grep of hermes_cli/config.py and desktop settings-manifest.ts returned no matches
resource: agentmemory://observation/obs_mxyhjglx_7335d51b8a37
tags: ["grep search", "config.py", "settings-manifest.ts", "workspace directory configuration", "commandrun"]
timestamp: 2026-12-22T09:12:18.645813+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

A terminal search was run to locate configuration keys for project directory/workspace location in the Hermes CLI and desktop settings manifest. Both greps returned zero matches, so the config keys are likely named differently or defined elsewhere in the codebase.

## Facts
- Command run in /Users/davec/.hermes/hermes-agent via terminal tool (call_46a097c8e5b8a79210e82f7b), duration ~90ms, exit code 0, no error.
- First grep for "default_project|project_dir|workdir" in hermes_cli/config.py produced no output (no matches).
- Second grep for "Workspace" in apps/desktop/src/app/settings/settings-manifest.ts produced no output (no matches).
- Combined output was only the "---" separator, indicating neither pattern was found in either file.

## Concepts
- grep search
- config.py
- settings-manifest.ts
- workspace directory configuration

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/settings/settings-manifest.ts`

_Importance: 3 · Confidence: 1_
