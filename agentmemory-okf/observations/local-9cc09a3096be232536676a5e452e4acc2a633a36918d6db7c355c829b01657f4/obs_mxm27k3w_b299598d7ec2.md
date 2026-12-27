---
type: Error
title: skill_manage patch failed: old_string not found in carltoncrafted-website
description: Post-tool-call error during batch patch on carltoncrafted-website skill
resource: agentmemory://observation/obs_mxm27k3w_b299598d7ec2
tags: ["skill patch management", "string replacement failure", "batch rollback", "error"]
timestamp: 2026-12-13T16:29:54.956203+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

A batch of two patch operations on the carltoncrafted-website skill failed at the second operation because the old_string did not match the current file content. The entire batch was rolled back. The error output suggests nearby sections around lines 169-181 for context on what text actually exists.

## Facts
- Tool: skill_manage with two patch operations on skill 'carltoncrafted-website'
- Error: operations[1] (second patch) failed — Could not find a match for old_string in the file
- First patch targeted `.addons` section; second patch targeted AI image generation lettering guidance near lines 171-175
- Batch aborted; all touched skills rolled back; status error, duration 159ms
- Task ID: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4

## Concepts
- skill patch management
- string replacement failure
- batch rollback

## Files
- `carltoncrafted-website`

_Importance: 5 · Confidence: 1_
