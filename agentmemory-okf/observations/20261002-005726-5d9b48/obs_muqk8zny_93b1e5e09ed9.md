---
type: file_edit
title: Patched hermes-desktop skill docs on profile switching and rail
description: Added guidance that Manage Profiles cannot activate a profile and rail dropdown behavior
resource: agentmemory://observation/obs_muqk8zny_93b1e5e09ed9
tags: ["skill_manage patch", "profile switching", "profile rail", "PROFILE_DROPDOWN_THRESHOLD", "React component-local state", "per-session profiles", "keyboard shortcuts for profile activation", "file_edit"]
timestamp: 2026-10-02T06:06:52.556391+00:00
source: agentmemory
session_id: 20261002_005726_5d9b48
importance: 5
confidence: 1
---
# Summary

Patched the hermes-desktop skill to document that clicking a profile in the Manage Profiles panel is a no-op by design (it only sets local selected state for the detail pane) and to enumerate the actual activation paths (/profile, keyboard shortcuts, rail click). Also documented that the rail shows no dropdown unless profile count exceeds PROFILE_DROPDOWN_THRESHOLD (13), avoiding false bug reports and unnecessary debugging.

## Facts
- Two patch operations applied successfully to the "hermes-desktop" skill; one targeted references/profile-rail-pulse.md, the second the skill's main doc (file_path reported null).
- Manage Profiles panel cannot activate a profile: row click only calls setSelectedName(profile.name) (component-local state feeding the detail pane); row "…" menu offers Rename and Delete only. "Clicked a profile and nothing happened" is by design, not a bug.
- Real profile activation paths: `/profile <name>` in composer; Cmd1…Cmd9 for first nine named profiles (CmdOpt1…CmdOpt9 for 10–18); CmdShift] / CmdShift[ to cycle next/previous; CmdD back to default; clicking the square on the rail.
- `/profile <name>` retargets the NEXT new chat and the current empty draft; already-open threads keep the profile they were created in (profiles are per-session, switching never migrates existing conversation).
- No dropdown expected below threshold: rail collapses to a dropdown only at MORE than PROFILE_DROPDOWN_THRESHOLD (13). Under that it is a horizontally scrolling strip of squares; users scroll or drag squares to reorder.
- Lowering the threshold should only be offered if asked, since the dropdown drops drag-reorder and right-click square actions.
- references/profile-rail-pulse.md also lists relevant files, including src/store/session.ts with $finishedSessionIds and setSessionFinished.

## Concepts
- skill_manage patch
- profile switching
- profile rail
- PROFILE_DROPDOWN_THRESHOLD
- React component-local state
- per-session profiles
- keyboard shortcuts for profile activation

## Files
- `references/profile-rail-pulse.md`
- `src/store/session.ts`

_Importance: 5 · Confidence: 1_
