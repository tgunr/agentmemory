---
type: Error
title: macos-quicklook skill creation failed and rolled back
description: A skill_manage batch aborted because one write path was outside allowed skill directories.
resource: agentmemory://observation/obs_muh44kp9_30c42a4d8d75
tags: ["skill_manage", "skill creation", "macOS Quick Look", "UTI", "Quick Look plugin", "LaunchServices", "mdls", "qlmanage", "error"]
timestamp: 2026-09-25T15:25:37.099421+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 3
confidence: 1
---
# Summary

A skill creation batch was attempted to document a macOS Quick Look troubleshooting workflow. It failed on an invalid reference path, so the entire batch was aborted and prior changes were rolled back. The workflow content included metadata checks with mdls, plugin discovery, LaunchServices registration, cache refresh with qlmanage, and verification.

## Facts
- The skill_manage call attempted to create a macos-quicklook skill describing Quick Look preview and DXF plugin conflicts.
- The batch failed at operations[1], a write_file operation for macos-quicklook/references/quicklook-commands.md.
- The path was rejected because files must be under assets, references, scripts, or templates.
- The error reported that the batch aborted and all touched skills were rolled back.
- The first operation had completed before the failure.

## Concepts
- skill_manage
- skill creation
- macOS Quick Look
- UTI
- Quick Look plugin
- LaunchServices
- mdls
- qlmanage
- file path validation
- rollback

## Files
- `macos-quicklook/references/quicklook-commands.md`

_Importance: 3 · Confidence: 1_
