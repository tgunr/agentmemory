---
type: file_edit
title: Patched hermes-desktop SKILL.md with mini.local shipping procedure
description: skill_manage patch added asar repack, code-signing, and verification instructions
resource: agentmemory://observation/obs_mtd6txpz_f6adf373be4a
tags: ["skill_manage patch", "app.asar repack", "macOS ad-hoc codesign", "Gatekeeper quarantine", "SKILL.md documentation", "file_edit"]
timestamp: 2026-08-28T16:50:32.564790+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched the hermes-desktop skill's SKILL.md, appending detailed deployment instructions for mini.local. The addition covers the failing dist:mac code-signing stage, the shared inode between /Applications/Hermes.app and the release build, an ad-hoc codesign workaround, quarantine removal, and bundle verification via marker grepping. This matters because it documents a destructive asar swap requiring explicit user consent before execution.

## Facts
- Tool skill_manage performed action "patch" on skill "hermes-desktop"
- Replaced old_string with new_string in SKILL.md (1 replacement)
- New content documents rolling dev build flow on mini.local: npm run dist:mac, app.asar location, code-signing workaround for node-pty/pty.node
- Includes bash script to force-quit main Hermes PID, backup app.asar, ad-hoc codesign, remove quarantine, and open app
- References references/gateway-switcher-far-left.md for gateway-UI markers (iconOnly, pb-1.5 pt-0.5 present; profile-rail-rest-square, gateway-switcher absent)
- Output confirmed success: "Patched SKILL.md in skill 'hermes-desktop' (1 replacement)"

## Concepts
- skill_manage patch
- app.asar repack
- macOS ad-hoc codesign
- Gatekeeper quarantine
- SKILL.md documentation

## Files
- `hermes-desktop/SKILL.md`

_Importance: 5 · Confidence: 1_
