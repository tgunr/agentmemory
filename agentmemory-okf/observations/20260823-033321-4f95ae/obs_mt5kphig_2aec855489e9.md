---
type: file_edit
title: Update Ollama exclusion logic in suspend-mini.sh
description: Changing exclusion keyword from 'gateway' to 'hermes'
resource: agentmemory://observation/obs_mt5kphig_2aec855489e9
tags: ["launchd", "shell scripting", "process management", "Ollama", "file_edit"]
timestamp: 2026-08-23T08:56:50.148548+00:00
source: agentmemory
session_id: 20260823_033321_4f95ae
importance: 5
confidence: 1
---
# Summary

Modified the suspend script to skip unloading Ollama jobs that contain 'hermes' in their label. This prevents the system from killing the local Ollama instance used by the Hermes integration.

## Facts
- The script identifies Ollama launchd jobs to unload when suspending.
- The exclusion filter was changed from 'gateway' to 'hermes' to prevent stopping the Hermes-specific Ollama integration.
- This ensures local models remain functional on the laptop during suspension.

## Concepts
- launchd
- shell scripting
- process management
- Ollama

## Files
- `/Users/davec/.hermes/scripts/suspend-mini.sh`

_Importance: 5 · Confidence: 1_
