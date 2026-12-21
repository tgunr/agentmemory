---
type: Error
title: Skill creation failed due to 60-char description limit
description: post_tool_call hook, task 81c3f328-f1b1-4c58-8f57-67b28a3602a1
resource: agentmemory://observation/obs_mxf0alfd_95bcc31361b6
tags: ["skill description length limit", "batch skill rollback", "skill index constraint", "error"]
timestamp: 2026-12-08T18:01:54.169274+00:00
source: agentmemory
session_id: local-87b19e787e0df075e2431149ef544ec9417eb902a6b4fdf37fd691383558340f
importance: 5
confidence: 1
---
# Summary

A batch skill operation failed because the description for the new 'carltoncrafted-website' skill exceeded the 60-character index limit at 70 characters. The entire batch was aborted and all touched skills rolled back, including pending patches to 'samba-mount-access'. The error requires the skill description to be one sentence ending with a period, without repeating the category name, with details moved into the skill body.

## Facts
- Task ID: 81c3f328-f1b1-4c58-8f57-67b28a3602a1
- Tool call ID: call_d3d39309a3b392804b3ff421
- Skill 'carltoncrafted-website' create operation failed: description is 70 chars, must fit 60-char skill index
- Batch aborted, all touched skills rolled back including patches to samba-mount-access
- Duration: 706ms, status: error

## Concepts
- skill description length limit
- batch skill rollback
- skill index constraint

## Files
- `carltoncrafted-website`
- `samba-mount-access`

_Importance: 5 · Confidence: 1_
