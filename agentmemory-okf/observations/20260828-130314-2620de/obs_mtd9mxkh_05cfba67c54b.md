---
type: file_edit
title: Patched /pu command in config.yaml to remove --no-cd flag
description: Edited ~/.hermes/profiles/cc/config.yaml pu exec command
resource: agentmemory://observation/obs_mtd9mxkh_05cfba67c54b
tags: ["config patching", "hermes profile config", "command definition edit", "file_edit"]
timestamp: 2026-08-28T18:09:04.622714+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

A Python script safely patched the pu command definition in the Hermes cc profile config, removing the --no-cd flag so the projects.py use command now changes directory. The edit was anchored on the exact old text to avoid unintended changes, with a timestamped backup created first.

## Facts
- File edited: /Users/davec/.hermes/profiles/cc/config.yaml (lines ~642-646)
- Backed up original to /tmp/config.yaml.bak-<timestamp> before editing
- Old command: python3 ~/.hermes/skills/productivity/projects/scripts/projects.py use --no-cd "$1"
- New command: python3 ~/.hermes/skills/productivity/projects/scripts/projects.py use "$1"
- Removed --no-cd flag from the pu exec command
- Change verified via sed output showing updated command

## Concepts
- config patching
- hermes profile config
- command definition edit

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 5 · Confidence: 1_
