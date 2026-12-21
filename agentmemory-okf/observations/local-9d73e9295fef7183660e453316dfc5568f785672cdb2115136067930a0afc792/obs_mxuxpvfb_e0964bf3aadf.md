---
type: CommandRun
title: video_analyze tool failed with 400 invalid_request_error
description: Attempting to analyze YouTube Shorts video about powder coating and heat gun on wood
resource: agentmemory://observation/obs_mxuxpvfb_e0964bf3aadf
tags: ["video_analyze tool", "invalid_request_error", "YouTube Shorts analysis", "commandrun"]
timestamp: 2026-12-19T21:34:06.935312+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

The video_analyze tool was invoked to analyze a YouTube Shorts video asking about powder coating with a laser and heat gun use on wood, but it failed with an HTTP 400 invalid_request_error on the messages.0.content parameter. The tool returned success: false after 5238 ms, and no video analysis was produced.

## Facts
- Tool name: video_analyze
- Status: error, is_error: true
- Error code: 400, type: invalid_request_error, param: messages.0.content
- Duration: 5238 ms
- Task ID: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
- Tool call ID: call_6ac9bf11da814629e70918a2
- Video URL: https://youtube.com/shorts/Gw9DjR8m4Uw
- Question asked: whether video uses powder coat with laser, heat gun on wood, and what materials/steps are shown

## Concepts
- video_analyze tool
- invalid_request_error
- YouTube Shorts analysis

_Importance: 5 · Confidence: 1_
