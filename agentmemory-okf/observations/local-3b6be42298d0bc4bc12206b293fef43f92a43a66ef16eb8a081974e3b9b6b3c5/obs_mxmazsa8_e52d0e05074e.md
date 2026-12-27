---
type: file_edit
title: Patched restore-local-build.sh to install fresh build into /Applications/Hermes.app
description: hermes-desktop project via skill_manage patch
resource: agentmemory://observation/obs_mxmazsa8_e52d0e05074e
tags: ["shell script patching", "macOS codesign ad-hoc signing and verification", "app bundle staging", "hermes-desktop build restore", "file_edit"]
timestamp: 2026-12-13T20:35:48.848165+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A patch was applied to scripts/restore-local-build.sh in the hermes-desktop project. The inserted block stages a fresh local build into /Applications/Hermes.app when that path is a real bundle (not a symlink): it timestamps and moves the old copy aside, dittos the new build in, re-signs ad-hoc, verifies the signature strictly, and updates APP so relaunch uses the installed copy. This prevents the launcher from opening a stale upstream bundle after a local rebuild.

## Facts
- Applied skill_manage patch to scripts/restore-local-build.sh (project: hermes-desktop)
- Added logic: if /Applications/Hermes.app exists and is not a symlink, back it up to $INSTALLED.prev-<timestamp>, copy fresh build with ditto, re-sign ad-hoc with codesign --force --deep --sign -, verify with codesign --verify --deep --strict, then set APP to $INSTALLED
- Purpose: ensure relaunch opens the fresh local build rather than a stale upstream bundle when /Applications/Hermes.app is a real bundle rather than a dev-host symlink
- Patch succeeded (operations_applied: 1, duration 186ms, no errors)

## Concepts
- shell script patching
- macOS codesign ad-hoc signing and verification
- app bundle staging
- hermes-desktop build restore

## Files
- `scripts/restore-local-build.sh`

_Importance: 5 · Confidence: 1_
