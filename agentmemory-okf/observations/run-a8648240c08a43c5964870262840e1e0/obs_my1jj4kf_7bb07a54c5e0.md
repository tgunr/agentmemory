---
type: CommandRun
title: Extracted Music.app entitlements via SSH
description: Ran codesign -d --entitlements on mini.local for /System/Applications/Music.app
resource: agentmemory://observation/obs_my1jj4kf_7bb07a54c5e0
tags: ["macOS code signing entitlements", "Music.app entitlements", "SSH remote command execution", "plutil property list parsing", "commandrun"]
timestamp: 2026-12-24T12:31:20.799612+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

A terminal command was run over SSH to mini.local to dump the code-signing entitlements of the system Music.app. The command piped codesign output through plutil to pretty-print the property list, revealing numerous Apple private and public entitlements granted to Music.app, including media, payment, authentication, and system-level access rights. This matters because it exposes the app's sandbox capabilities and trusted entitlements on the remote macOS host.

## Facts
- Tool: terminal, command executed via SSH to mini.local
- Command: ssh mini.local 'codesign -d --entitlements :- /System/Applications/Music.app 2>/dev/null | plutil -p - 2>&1 | head -80'
- Target: /System/Applications/Music.app entitlements extracted using codesign and plutil
- Output includes entitlements: adi-client=409835401, com.apple.application-identifier=com.apple.Music, com.apple.developer.group-session=true, com.apple.developer.shared-with-you=true, com.apple.itunesstored.private=true, com.apple.private.applemediaservices=true, com.apple.private.swc.system-app=true, and many others
- Task ID: run_a8648240c08a43c5964870262840e1e0, Tool call ID: call_9654f60526e10a87e3dbec04, Duration: 839ms, Status: ok, Error: null

## Concepts
- macOS code signing entitlements
- Music.app entitlements
- SSH remote command execution
- plutil property list parsing

## Files
- `/System/Applications/Music.app`

_Importance: 5 · Confidence: 1_
