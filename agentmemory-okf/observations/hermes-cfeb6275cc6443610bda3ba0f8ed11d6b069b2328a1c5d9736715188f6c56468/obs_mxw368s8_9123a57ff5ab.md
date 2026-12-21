---
type: conversation
title: Freefall macOS permission troubleshooting and reset
description: Post-tool-use hook analyzing Freefall 0.3.0 Screen Recording / Accessibility permission failures
resource: agentmemory://observation/obs_mxw368s8_9123a57ff5ab
tags: ["TCC permissions", "tccutil reset", "code signing identity mismatch", "macOS Screen Recording", "macOS Accessibility", "ad-hoc signing", "conversation"]
timestamp: 2026-12-20T16:54:35Z
source: agentmemory
session_id: hermes-cfeb6275cc6443610bda3ba0f8ed11d6b069b2328a1c5d9736715188f6c56468
importance: 6
confidence: 1
---
# Summary

Freefall's Screen Recording and Accessibility permissions were off because the previously installed ad-hoc signed app had TCC grants tied to its cdhash, while the new branch build is signed with a different Freefall Local Signing identity (bundle id ai.freefall.app). The stale TCC entries were reset via tccutil for both ScreenCapture and Accessibility, and the app was relaunched. The user must now trigger fresh permission prompts from Freefall's Settings → Permissions and enable the toggles in System Settings.

## Facts
- App: Freefall 0.3.0 on macOS Version 27.0 (Build 26A428), Mac16,10
- Model: kilo/kilo-auto/efficient, key saved; brain connected at ws://127.0.0.1:8765/v1/session
- Old /Applications/Freefall.app was ad-hoc signed (cdhash 4b3c0714…); TCC grants pinned to that cdhash do not match new build
- New branch build signed with Freefall Local Signing identity (identifier ai.freefall.app, certificate leaf 343e353f…)
- Ran: tccutil reset ScreenCapture ai.freefall.app and tccutil reset Accessibility ai.freefall.app to clear stale ad-hoc entries
- Relaunched /Applications/Freefall.app (pid 19142, brain pid 19146, provider kilo:kilo-auto/efficient)
- Freefall no longer appears in Screen & System Audio Recording list until it re-requests permission
- Next step: user must click permission buttons in Freefall Settings → Permissions to trigger macOS prompts, then toggle ON in System Settings → Privacy & Security for both Screen Recording and Accessibility

## Concepts
- TCC permissions
- tccutil reset
- code signing identity mismatch
- macOS Screen Recording
- macOS Accessibility
- ad-hoc signing

## Files
- `/Applications/Freefall.app`

_Importance: 6 · Confidence: 1_
