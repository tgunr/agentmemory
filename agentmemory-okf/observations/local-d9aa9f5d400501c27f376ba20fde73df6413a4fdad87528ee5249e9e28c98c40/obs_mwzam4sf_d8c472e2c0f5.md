---
type: CommandRun
title: Read AppleScript source from macOS Automator workflow plist
description: Inspected Categorize Panel workflow action parameters via Python plistlib
resource: agentmemory://observation/obs_mwzam4sf_d8c472e2c0f5
tags: ["macOS Automator workflow", "AppleScript", "plistlib", "プリストリスト", "commandrun"]
timestamp: 2026-11-27T18:06:29.823647+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 3
confidence: 1
---
# Summary

A Python one-liner was run to load the Categorize Panel Automator workflow's document.wflow plist and print the beginning of the AppleScript action source. The source begins with an on run handler and sets a categoriesBase path to /Volumes/design/Laser/Panels/. This was a read-only inspection to verify the plist structure before further modifications.

## Facts
- WORKFLOW_DIR set to $HOME/Library/Services/Categorize Panel.workflow/Contents
- Read document.wflow plist using plistlib and extracted actions[0].action.ActionParameters.source
- AppleScript source starts with: on run {input, parameters} sets categoriesBase to /Volumes/design/Laser/Panels/
- Command exited 0 with no error; auto-approved due to prior 'always' approval for -c script execution

## Concepts
- macOS Automator workflow
- AppleScript
- plistlib
- プリストリスト

## Files
- `$HOME/Library/Services/Categorize Panel.workflow/Contents/document.wflow`

_Importance: 3 · Confidence: 1_
