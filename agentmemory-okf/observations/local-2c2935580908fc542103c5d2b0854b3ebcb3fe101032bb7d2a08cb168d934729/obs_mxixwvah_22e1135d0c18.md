---
type: Error
title: skill_view failed: patch-stack-replay.md not found in git-workflows
description: Tool call skill_view for skill 'git-workflows' requested missing file references/patch-stack-replay.md
resource: agentmemory://observation/obs_mxixwvah_22e1135d0c18
tags: ["skill_view", "git-workflows", "file not found", "error"]
timestamp: 2026-12-11T12:06:19.241456+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

A skill_view call attempted to read references/patch-stack-replay.md from the git-workflows skill, but the file does not exist. The skill returned two alternative reference files instead, suggesting the caller use one of those paths. This is a routine lookup failure with no system impact.

## Facts
- Tool: skill_view, skill name: git-workflows
- Requested file: references/patch-stack-replay.md
- Status: error, duration: 101ms
- Available files in references: references/merge-conflict-resolution.md, references/rebase-partial-clone.md
- Task ID: f7ba017f-aab1-4f4b-9288-c281cf1b6597, Tool call ID: call_c3aa6a07f2f95366e47dff1f

## Concepts
- skill_view
- git-workflows
- file not found

## Files
- `references/patch-stack-replay.md`
- `references/merge-conflict-resolution.md`
- `references/rebase-partial-clone.md`

_Importance: 3 · Confidence: 1_
