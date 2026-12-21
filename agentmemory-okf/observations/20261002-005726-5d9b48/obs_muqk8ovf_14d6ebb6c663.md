---
type: FileRead
title: Profile rail pulse behavior reference for hermes-desktop
description: Skill reference doc describing sidebar profile highlighting of unfinished/finished sessions
resource: agentmemory://observation/obs_muqk8ovf_14d6ebb6c663
tags: ["profile rail pulse behavior", "session state atoms", "persist until acknowledged notification pattern", "ProfileSquare vs ProfilePill component parity", "CSS variable-driven pulse styling", "React sidebar component wiring", "Vitest and Electron asar bundle verification", "fileread"]
timestamp: 2026-10-02T06:06:38.569230+00:00
source: agentmemory
session_id: 20261002_005726_5d9b48
importance: 5
confidence: 1
---
# Summary

The skill view returned a reference doc defining how the hermes-desktop sidebar profile rail pulses for sessions needing attention and for newly finished sessions. It documents the persist-until-acknowledged design rule and a pitfall where the default profile's ProfilePill was never wired to pulse logic. This matters because any profile rail change must preserve pulse clearing semantics and update both square and pill components.

## Facts
- $attentionSessionIds holds sessions blocked on user input (clarify/approval) and drives the attention pulse (red/urgent dot).
- $finishedSessionIds holds sessions that transitioned from working to idle and drives the finished pulse (green/success glow); both are arrays of stored session ids mapped to profile keys via $sessions in ProfileRail.
- Pulses persist indefinitely and are only removed when the user opens that specific session ($activeSessionId changes) or switches to its profile via selectProfile / newSessionInProfile; this replaced an old ~10s auto-decay.
- Default profile renders as ProfilePill (home/layers) not ProfileSquare, so the original pulse logic only wired ProfileSquare and the default never pulsed; fix is to pass pulseAttention / pulseFinished and the --profile-pulse-color CSS variable to ProfilePill identically.
- Relevant source files: src/store/session.ts ($finishedSessionIds, setSessionFinished, clearFinishedSessionsForProfile, $activeSessionId subscriber), src/store/profile.ts (selectProfile, newSessionInProfile, normalizeProfileKey), src/app/chat/sidebar/profile-switcher.tsx (ProfileSquare, ProfilePill, classes profile-attention-pulse and profile-finished-pulse), src/app/chat/sidebar/styles.css (pulse keyframes and CSS variables).
- Verification: cd hermes-agent/apps/desktop then npx vitest run src/store/session.test.ts, npx vitest run src/app/chat/sidebar, npm run build; after shipping confirm bundle helper via npx --yes @electron/asar list /Applications/Hermes.app/Contents/Resources/app.asar | grep -E 'index-.*\.js$'.

## Concepts
- profile rail pulse behavior
- session state atoms
- persist until acknowledged notification pattern
- ProfileSquare vs ProfilePill component parity
- CSS variable-driven pulse styling
- React sidebar component wiring
- Vitest and Electron asar bundle verification

## Files
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/references/profile-rail-pulse.md`
- `src/store/session.ts`
- `src/store/profile.ts`
- `src/app/chat/sidebar/profile-switcher.tsx`
- `src/app/chat/sidebar/styles.css`

_Importance: 5 · Confidence: 1_
