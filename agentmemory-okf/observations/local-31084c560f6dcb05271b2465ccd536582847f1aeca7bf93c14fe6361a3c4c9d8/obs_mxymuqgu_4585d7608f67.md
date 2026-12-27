---
type: Error
title: execute_code blocked: unattended single-query Python execution denied
description: post_tool_call hook, task d6c144f5-544c-42e4-85af-cc00ab83a9f0
resource: agentmemory://observation/obs_mxymuqgu_4585d7608f67
tags: ["execute_code blocking", "single-query mode approval", "unattended session security", "ffprobe audio validation", "MP3 playlist verification", "error"]
timestamp: 2026-12-22T11:41:02.718461+00:00
source: agentmemory
session_id: local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8
importance: 5
confidence: 1
---
# Summary

A Python validation script intended to audit MP3 files against an expected playlist was blocked by the execute_code policy because it runs arbitrary local Python with subprocess calls in an unattended single-query Hermes session. The code never executed; the user is directed to use normal tools or explicitly approve single-query mode.

## Facts
- Tool execute_code returned status error, is_error: true
- Block reason: arbitrary local Python including subprocess calls bypass shell-string approval checks in unattended single-query mode (-q)
- Session started by Hermes turn, not a user present to approve; approvals.single_query_mode not set to approve
- tool_call_id: call_e6ab88dcff669e3cb1d73486; duration_ms: 3336; tool_calls_made: 0; code did not run
- Blocked code would scan /Volumes/alpha/media/newmusic/Top songs for .mp3 files, compare against /tmp/pl_list.txt, validate durations via ffprobe, flag tiny files (<100,000 bytes), and count lines in .archive.txt

## Concepts
- execute_code blocking
- single-query mode approval
- unattended session security
- ffprobe audio validation
- MP3 playlist verification

## Files
- `/Volumes/alpha/media/newmusic/Top songs`
- `/tmp/pl_list.txt`
- `/Volumes/alpha/media/newmusic/.archive.txt`

_Importance: 5 · Confidence: 1_
