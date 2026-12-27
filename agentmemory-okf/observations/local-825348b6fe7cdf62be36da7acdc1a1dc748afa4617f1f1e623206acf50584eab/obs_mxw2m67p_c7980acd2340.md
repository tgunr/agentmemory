---
type: CommandRun
title: Freefall app readiness and configuration check
description: Terminal command inspected running processes, readiness.json, defaults, and keychain
resource: agentmemory://observation/obs_mxw2m67p_c7980acd2340
tags: ["macOS application readiness check", "Freefall app diagnostics", "user defaults plist", "macOS keychain generic password", "screen recording permission", "accessibility permission", "commandrun"]
timestamp: 2026-12-20T16:38:58.549855+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command gathered Freefall app status: no process was running, readiness.json reports missing model key and missing screen-recording permission, user defaults configure the Kilo provider and screen capture mode, and a keychain entry for ai.freefall.app exists. This matters because it documents the app's permission gaps and connection endpoint before further setup or troubleshooting.

## Facts
- Command exited 0 with no error; pgrep found no running Freefall/freefall.cli process
- readiness.json at /Users/davec/Library/Application Support/Freefall/readiness.json shows provider=Kilo, accessibility=true, microphone=not-asked, model_key=missing, screen_recording=false, problems=["screen-recording","model-key"], checked_at=2026-12-20T16:38:14Z
- defaults read ai.freefall.app reveals brainURL=ws://127.0.0.1:8765/v1/session, captureMode=screen, mode=drive, model="kilo-auto/efficient", onboarded=1, disclosureRecipients includes Google, Kilo Code, OpenAI, OpenRouter
- Keychain contains generic password ai.freefall.app in /Users/davec/Library/Keychains/login.keychain-db, class genp

## Concepts
- macOS application readiness check
- Freefall app diagnostics
- user defaults plist
- macOS keychain generic password
- screen recording permission
- accessibility permission

## Files
- `/Users/davec/Library/Application Support/Freefall/readiness.json`
- `/Users/davec/Library/Keychains/login.keychain-db`

_Importance: 5 · Confidence: 1_
