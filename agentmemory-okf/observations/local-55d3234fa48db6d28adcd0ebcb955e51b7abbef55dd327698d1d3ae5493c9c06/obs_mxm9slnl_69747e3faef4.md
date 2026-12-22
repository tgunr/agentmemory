---
type: Error
title: Skill creation failed: email-dns-auth description exceeds 60-char index limit
description: Post-tool-call hook reported error on task 070ce59b-03d7-446a-a8ef-6deab5a60122
resource: agentmemory://observation/obs_mxm9slnl_69747e3faef4
tags: ["skill index description length limit", "batch rollback on skill creation failure", "email-dns-auth skill", "error"]
timestamp: 2026-12-13T20:02:14.049259+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 5
confidence: 1
---
# Summary

An attempt to create the skill 'email-dns-auth' failed because its description field was 245 characters, exceeding the 60-character limit for the skill index. The entire batch was aborted and all touched skills rolled back. The guidance is to move detail into the skill body and keep the index description to a single sentence under 60 characters.

## Facts
- Tool call ID: call-ef8ba5f7-86b2-4177-b46f-f0df3b9f8ca8
- Skill name: email-dns-auth; action: create
- Description was 245 characters; skill index allows max 60 characters (one sentence, trigger first, ends with a period, no category name repetition)
- Error message states batch was aborted and all touched skills were rolled back
- Duration: 156 ms; status: error; is_error: true
- Skill content covers SPF/DKIM/DMARC DNS email authentication order of operations, verification, and pitfalls

## Concepts
- skill index description length limit
- batch rollback on skill creation failure
- email-dns-auth skill

## Files
- `email-dns-auth`

_Importance: 5 · Confidence: 1_
