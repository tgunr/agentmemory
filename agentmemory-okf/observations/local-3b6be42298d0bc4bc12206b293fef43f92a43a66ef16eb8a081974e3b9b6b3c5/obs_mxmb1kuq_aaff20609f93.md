---
type: CommandRun
title: Read Hermes desktop config section
description: Ran terminal grep/sed to inspect ~/.hermes/config.yaml desktop settings
resource: agentmemory://observation/obs_mxmb1kuq_aaff20609f93
tags: ["Hermes config.yaml", "YAML configuration", "desktop settings", "commandrun"]
timestamp: 2026-12-13T20:37:12.530828+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

A terminal command searched ~/.hermes/config.yaml for the desktop section and printed it along with the next six lines. The output revealed display and repo_scan settings relevant to Hermes desktop behavior, with no errors encountered.

## Facts
- Command ran in /Users/davec/.hermes with 92ms duration and exit code 0
- config.yaml line 232 defines the desktop section
- desktop.repo_scan_enabled is false
- desktop.display.background_process_notifications is set to concise
- desktop.display.bell_on_complete is false
- desktop.display.busy_input_mode is steer
- desktop.display.cleanup_progress is false

## Concepts
- Hermes config.yaml
- YAML configuration
- desktop settings

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
