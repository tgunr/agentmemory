---
type: file_edit
title: Updated code signing settings in project.yml
description: Xcode project YAML code signing configuration change
resource: agentmemory://observation/obs_mub0dobo_b5ead4051510
tags: ["Xcode code signing configuration", "hardened runtime", "project.yml", "file_edit"]
timestamp: 2026-09-21T08:54:06.175885+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

Applied a patch to project.yml enabling code signing for the Xcode project. The update sets a Developer ID Application signing identity, adds a development team, and enables both code signing required and hardened runtime, moving from unsigned/local development settings to production signing configuration.

## Facts
- Modified /Users/davec/Work/spotlights/DXF/project.yml
- Changed CODE_SIGN_IDENTITY from "-" to "Developer ID Application"
- Added DEVELOPMENT_TEAM: BG856GB4D8
- Changed CODE_SIGNING_REQUIRED from "NO" to "YES"
- Changed ENABLE_HARDENED_RUNTIME from "NO" to "YES"
- Patch succeeded with lint status ok

## Concepts
- Xcode code signing configuration
- hardened runtime
- project.yml

## Files
- `/Users/davec/Work/spotlights/DXF/project.yml`

_Importance: 5 · Confidence: 1_
