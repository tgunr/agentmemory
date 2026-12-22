---
type: file_edit
title: Disable desktop-commander tool in Hermes config
description: Added enabled: false to npx tool config in config.yaml
resource: agentmemory://observation/obs_mtf3tick_c0322729258e
tags: ["Hermes config", "desktop-commander", "YAML patch", "tool configuration", "file_edit"]
timestamp: 2026-08-30T01:01:46.145717+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

A patch edit inserted "enabled: false" into the desktop-commander tool configuration block in the Hermes profile config.yaml, disabling that tool while preserving its npx command and arguments. The change was validated with a successful lint check.

## Facts
- Patch applied to /Users/davec/.hermes/profiles/default/config.yaml
- Added line "enabled: false" after argument '@wonderwhy-er/desktop-commander'
- Tool command: npx -y @wonderwhy-er/desktop-commander
- Lint check passed with status ok
- Diff confirms insertion at line 114 context in the file

## Concepts
- Hermes config
- desktop-commander
- YAML patch
- tool configuration

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
