---
type: FileRead
title: Profile rail pulse behavior reference read for hermes-desktop
description: Skill: hermes-desktop | File: references/profile-rail-pulse.md
resource: agentmemory://observation/obs_mun5d8t3_0f4cce408a22
tags: ["profile rail pulse state management", "ProfileSquare ProfilePill pulse wiring", "hermes-desktop sidebar session state", "fileread"]
timestamp: 2026-09-29T20:46:58.261186+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

Read the hermes-desktop skill reference document describing how the desktop sidebar profile rail highlights profiles needing attention via attention and finished pulses. The document specifies that finished pulses persist indefinitely until the user opens the session or switches profiles, correcting a prior 10-second auto-decay that broke glance awareness. It also identifies a pitfall where the default profile (rendered as ProfilePill) was excluded from pulsing because only ProfileSquare was wired, with the fix documented.

## Facts
- State atom $attentionSessionIds tracks sessions blocked on user input (clarify/approval) driving the attention pulse
- State atom $finishedSessionIds tracks sessions transitioning from working to idle driving the finished pulse
- Finished pulses persist until acknowledged: removed when user opens the session ($activeSessionId changes) or switches to the session's profile (selectProfile/newSessionInProfile)
- Default profile renders as ProfilePill, not ProfileSquare; original pulse logic only wired ProfileSquare so default profile never pulsed
- Fix: pass pulseAttention/pulseFinished and --profile-pulse-color CSS variable to ProfilePill exactly as for ProfileSquare
- Relevant files: src/store/session.ts, src/store/profile.ts, src/app/chat/sidebar/profile-switcher.tsx, src/app/chat/sidebar/styles.css
- Verification: npx vitest run src/store/session.test.ts; npx vitest run src/app/chat/sidebar; npm run build
- Post-ship check: npx --yes @electron/asar list /Applications/Hermes.app/Contents/Resources/app.asar | grep -E 'index-.*\.js$'

## Concepts
- profile rail pulse state management
- ProfileSquare ProfilePill pulse wiring
- hermes-desktop sidebar session state

## Files
- `references/profile-rail-pulse.md`

_Importance: 3 · Confidence: 1_
