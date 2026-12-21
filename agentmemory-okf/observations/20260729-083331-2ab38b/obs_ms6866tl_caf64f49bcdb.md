---
type: CommandRun
title: Extract profile-switcher.tsx diff from commit 9e5830ab8
description: Terminal command run in ~/.hermes/hermes-agent to diff a file and save output to /tmp
resource: agentmemory://observation/obs_ms6866tl_caf64f49bcdb
tags: ["git show", "git diff", "profile-switcher component", "desktop chat sidebar", "Hermes agent", "commandrun"]
timestamp: 2026-07-29T15:13:58.279045+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 2
confidence: 1
---
# Summary

A terminal command extracted the diff introduced by git commit 9e5830ab8 for the desktop chat sidebar profile-switcher component, saving it to a temporary file and reporting its line count. This was likely done to inspect changes to the profile switcher UI before further analysis or editing.

## Facts
- Command: cd ~/.hermes/hermes-agent && git show 9e5830ab8 -- apps/desktop/src/app/chat/sidebar/profile-switcher.tsx > /tmp/pulse-profile-switcher.diff && wc -l /tmp/pulse-profile-switcher.diff
- The diff was written to /tmp/pulse-profile-switcher.diff and contains 310 lines
- Command exited with code 0 and no errors
- Target file is apps/desktop/src/app/chat/sidebar/profile-switcher.tsx in the hermes-agent repository

## Concepts
- git show
- git diff
- profile-switcher component
- desktop chat sidebar
- Hermes agent

## Files
- `/tmp/pulse-profile-switcher.diff`
- `apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 2 · Confidence: 1_
