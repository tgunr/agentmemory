---
type: CommandRun
title: XTool community API search returns validation errors
description: Terminal command in /tmp/atomm probing allpage/search endpoint with two payload variants
resource: agentmemory://observation/obs_mxkvlbcg_aaf3aa527222
tags: ["API endpoint probing", "curl POST JSON request", "field validation error", "XTool community API", "XTool 社区 API", "commandrun"]
timestamp: 2026-12-12T20:36:53.296932+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

A terminal command probed the XTool community API's allpage/search endpoint with two different JSON payload shapes. Both attempts failed identically with server-side validation errors indicating required fields current, type, and types are missing, suggesting the API contract differs from the tried parameters. The command itself succeeded (exit 0), but the API responses carry code 10000 with Chinese validation messages.

## Facts
- Executed curl POST to https://xcs-api.xtool.com/community/v2/web/allpage/search from /tmp/atomm
- First payload: {"page":1,"pageSize":5}; second payload: {"pageNo":1,"pageSize":5,"processingType":"laser"}
- Both requests returned HTTP body with code 10000 and validation errors for required fields: current, type, types
- Error message in Chinese: "未知系统错误|Key: 'AllPageSearchV2Req.AllPageReq.CommonReq.current' Error:Field validation for 'current' failed on the 'required' tag"
- Command completed with exit_code 0, duration 4095ms, no shell error
- Task ID: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4

## Concepts
- API endpoint probing
- curl POST JSON request
- field validation error
- XTool community API
- XTool 社区 API

## Files
- `/tmp/atomm`

_Importance: 5 · Confidence: 1_
