---
type: Error
title: Skill creation failed: macOS TCC description too long
description: skill_manage batch aborted with all touched skills rolled back
resource: agentmemory://observation/obs_mufzo2uy_58debe9f3221
tags: ["macOS TCC permissions", "SSH daemon Full Disk Access", "skill description length limit", "tool batch rollback", "protected home directories", "error"]
timestamp: 2026-09-24T20:33:02.839729+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 4
confidence: 1
---
# Summary

A skill_manage batch tried to create a macOS TCC permissions skill plus supporting references. It failed before any operation completed because the skill description was 62 characters and exceeded the 60-character budget, which would be truncated. All touched skills were rolled back, so the intended guidance is not yet available.

## Facts
- skill_manage attempted to create skill `macos-tcc-permissions` in category `macos` and write supporting TCC reference files.
- The create operation failed at operations[0]: the skill description is 62 characters, but new skills must fit a 60-character system-prompt budget as one sentence, trigger first, ending with a period.
- Longer descriptions are truncated by the skill index to 57 characters plus `...`, which destroys routing signal; detail should move into the skill body.
- The batch returned success false with failed_index 0 and completed_before_failure 0; all touched skills were rolled back.
- The intended skill covers TCC `Operation not permitted` errors on `~/Desktop`, `~/Documents`, `~/Downloads`, and other protected paths, including SSH sessions where the accessing process is `/usr/sbin/sshd` rather than Terminal or iTerm2.
- The intended fix is System Settings, Privacy & Security, Full Disk Access or Files and Folders, granting `/usr/sbin/sshd` when needed, often via Cmd+Shift+G, then restarting the terminal or SSH session; there is no CLI or programmatic bypass.
- The intended workaround is to use non-protected paths such as `~/work/project`; supporting reference files were to list TCC-protected locations and give SSH daemon grant steps.

## Concepts
- macOS TCC permissions
- SSH daemon Full Disk Access
- skill description length limit
- tool batch rollback
- protected home directories

## Files
- `references/tcc-protected-paths.md`

_Importance: 4 · Confidence: 1_
