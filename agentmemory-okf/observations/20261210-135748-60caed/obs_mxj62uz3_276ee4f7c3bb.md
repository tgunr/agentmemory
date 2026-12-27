---
type: CommandRun
title: Patched shell-command-patterns skill with macOS U+202F filename guidance
description: skill_manage tool applied one patch operation successfully
resource: agentmemory://observation/obs_mxj62uz3_276ee4f7c3bb
tags: ["shell-command-patterns", "macOS U+202F narrow no-break space filename", "glob.glob", "file path encoding", "commandrun"]
timestamp: 2026-12-11T15:54:55.695382+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

A patch was applied to the shell-command-patterns skill via the skill_manage tool. The new content warns that macOS screenshot filenames contain a narrow no-break space (U+202F) before AM/PM rather than a normal space, which breaks file operations if retyped. It advises using glob patterns or variables instead, and in Python using glob.glob with repr(path) for debugging. The patch succeeded with one operation applied.

## Facts
- Tool: skill_manage, action: patch, skill name: shell-command-patterns
- Old string matched: "## Preference"
- New content documents that macOS screenshot filenames use U+202F narrow no-break space before AM/PM, not a regular space
- retyping such paths causes "No such file or directory" from cp, sips, and PIL.Image.open
- Recommended workaround: use glob patterns (refs/*12.51.40*.png, refs/*.png) or shell variables, never retype
- Python recommendation: resolve with glob.glob and print repr(path) when ls shows a file that cannot be opened
- Operation result: success=true, operations_applied=1

## Concepts
- shell-command-patterns
- macOS U+202F narrow no-break space filename
- glob.glob
- file path encoding

## Files
- `shell-command-patterns`

_Importance: 5 · Confidence: 1_
