---
type: file_edit
title: Patched hermes-desktop skill documentation
description: skill_manage replaced stale gateway warning with macOS signing, symlink, and restart guidance
resource: agentmemory://observation/obs_mxmb0ulk_e5a5fb6a2c38
tags: ["documentation patch", "macOS code signing", "gateway restart", "background job scheduling", "hermes-desktop", "file_edit"]
timestamp: 2026-12-13T20:36:38.504956+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A documentation patch was applied to the hermes-desktop skill via skill_manage, replacing an old warning about stale gateways with detailed guidance on macOS code signing after packing, dangling symlinks for restore-hermes-desktop, and constraints on running gateway restarts from background jobs. The patch succeeded, indicating the skill's operational notes were updated to prevent unsigned bundles, broken restore commands, and interrupted restart sessions.

## Facts
- Tool: skill_manage, action: patch, target: hermes-desktop
- New content covers npm run pack leaving macOS bundle unsigned, _desktop_macos_relaunchable_fixup requirement, dangling restore-hermes-desktop symlink, gateway restart blocked by live sessions/background turns
- Operation result: success=true, 1 operation applied
- Tool call ID: call_function_q1tbmafwyxyf_1, task ID: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5

## Concepts
- documentation patch
- macOS code signing
- gateway restart
- background job scheduling
- hermes-desktop

## Files
- `hermes-desktop`

_Importance: 5 · Confidence: 1_
