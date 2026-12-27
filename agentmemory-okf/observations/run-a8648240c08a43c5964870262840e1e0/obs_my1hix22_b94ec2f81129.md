---
type: CommandRun
title: SSH test of Music.app sandbox entitlements and Music media folder
description: Diagnostic command on mini.local verifying folder creation and inspecting Music.app codesign entitlements
resource: agentmemory://observation/obs_my1hix22_b94ec2f81129
tags: ["macOS app sandbox entitlements", "codesign entitlements dump", "Music.app media folder and Media.localized path", "SSH remote shell diagnostics", "commandrun"]
timestamp: 2026-12-24T11:35:11.834951+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

Ran an SSH diagnostic on mini.local to test whether a folder under the Music media library path can be created and to inspect Music.app's codesign entitlements. The filesystem operations succeeded and the entitlement dump was captured as part of diagnosing access to the Media.localized music directory.

## Facts
- SSH command to mini.local completed with exit code 0 in 939 ms; MKDIR_OK and TOUCH_OK both printed, confirming ~/Music/Music/Media.localized/Music/A-Ha directory creation and A-Ha_test.m4a file creation, then both were cleaned up with rmdir/rm.
- codesign -d --entitlements on /System/Applications/Music.app returned keys including com.apple.security.application-groups, com.apple.security.exception.files.home-relative-path.read-only, com.apple.private.security.storage.mobilesync.heritable, com.apple.private.security.restricted-application-groups, com.apple.security.exception.shared-preference.read-only, com.apple.security.exception.shared-preference.read-write, com.apple.security.personal-information.location, com.apple.security.exception.mach-lookup.global-name, and com.apple.security.temporary-exception.mach-lookup.global-name.
- No com.apple.security.app-sandbox key appeared in the filtered entitlement output, suggesting Music.app may not be sandboxed or the key is absent in this dump.

## Concepts
- macOS app sandbox entitlements
- codesign entitlements dump
- Music.app media folder and Media.localized path
- SSH remote shell diagnostics

## Files
- `/System/Applications/Music.app`
- `~/Music/Music/Media.localized/Music/A-Ha`
- `~/Music/Music/Media.localized/Music/A-Ha_test.m4a`

_Importance: 5 · Confidence: 1_
