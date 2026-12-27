---
type: CommandRun
title: YouTube video availability check returned UNPLAYABLE
description: execute_code fetched youtube.com/watch?v=ieXn7Tb7IoA and parsed ytInitialPlayerResponse
resource: agentmemory://observation/obs_mxz18e7v_a3e59e635cfb
tags: ["ytInitialPlayerResponse parsing", "YouTube playabilityStatus", "curl user-agent spoofing", "video availability check", "commandrun"]
timestamp: 2026-12-22T18:23:34.651704+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 5
confidence: 1
---
# Summary

A Python snippet fetched a YouTube watch page via curl with a browser user-agent, extracted the embedded ytInitialPlayerResponse JSON, and reported its playabilityStatus. The video ieXn7Tb7IoA is unavailable (UNPLAYABLE), confirming the video cannot be played. This matters because it establishes the target video is inaccessible through normal YouTube page parsing.

## Facts
- Tool: execute_code, task_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
- Script used curl with Chrome user-agent to fetch https://www.youtube.com/watch?v=ieXn7Tb7IoA
- ytInitialPlayerResponse was successfully extracted and parsed from HTML
- playabilityStatus: status="UNPLAYABLE", reason="Video unavailable"
- Error screen: title="Video unavailable", description="This video is not available"
- Exit code 0, duration 0.63s kernel time, 682 bytes stdout captured, no errors

## Concepts
- ytInitialPlayerResponse parsing
- YouTube playabilityStatus
- curl user-agent spoofing
- video availability check

## Files
- `https://www.youtube.com/watch?v=ieXn7Tb7IoA`

_Importance: 5 · Confidence: 1_
