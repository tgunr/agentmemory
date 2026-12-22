---
type: CommandRun
title: Skill creation failed: macos-quicklook description exceeds 60-char limit
description: skill_manage create action for macOS Quick Look troubleshooting skill
resource: agentmemory://observation/obs_muh439fp_969fd9a7e643
tags: ["skill management", "macOS Quick Look", "UTI mapping", "skill description length constraint", "commandrun"]
timestamp: 2026-09-25T15:24:35.840984+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 5
confidence: 1
---
# Summary

Attempted to create a macOS Quick Look troubleshooting skill via skill_manage, but creation failed because the description field was 89 characters, exceeding the 60-character system-prompt budget. The system requires short one-sentence descriptions that start with the trigger and end with a period; longer descriptions are truncated to 57 chars + "...", which destroys the routing signal. The entire batch was rolled back with no skills completed.

## Facts
- Skill name: macos-quicklook, version: 1.0.0, category: macos
- Error: Description "Use when fixing macOS Quick Look previews, UTI mapping, or conflicting DXF/appex plugins." is 89 chars — exceeds 60-char system-prompt budget
- Skill descriptions must be one sentence, trigger first, end with a period
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying routing signal
- All touched skills rolled back; batch aborted, completed_before_failure: 0
- Skill body covers mdls inspection, lsregister handler discovery, .appex plugin installation, qlmanage cache refresh, UTI matching pitfalls

## Concepts
- skill management
- macOS Quick Look
- UTI mapping
- skill description length constraint

## Files
- `skill://macos-quicklook`

_Importance: 5 · Confidence: 1_
