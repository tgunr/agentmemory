---
type: Error
title: skill_manage write_file failed: missing action key
description: post_tool_call hook for skill_manage
resource: agentmemory://observation/obs_mtnchan3_ea456f6e9c7c
tags: ["librosa audio analysis", "Krumhansl-Schmuckler key detection", "skill management API", "error"]
timestamp: 2026-09-04T19:26:22.216777+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 3
confidence: 1
---
# Summary

The skill_manage tool was invoked post_tool_call with a write_file operation containing Python audio analysis recipes using librosa, but the call failed because operations[0] was missing the required 'action' key. The content included working code for tempo detection, Krumhansl-Schmuckler key detection with specified major/minor profiles, backbeat vs four-on-the-floor classification, and RMS/spectral centroid analysis for structure and brightness.

## Facts
- Tool skill_manage was called with operations containing a write_file action
- Error returned: operations[0] needs an 'action'. success: false
- Content was Analysis Recipes for librosa covering tempo, key detection, backbeat classification, and structure/brightness
- KS major profile: [6.35, 2.23, 3.48, 2.33, 4.38, 4.09, 2.52, 5.19, 2.39, 3.66, 2.20, 2.88]
- KS minor profile: [6.33, 2.11, 3.09, 2.56, 2.98, 3.99, 2.19, 3.28, 2.98, 2.39, 2.88, 3.13]
- Worked example: A major won at 0.915 vs F# minor 0.776

## Concepts
- librosa audio analysis
- Krumhansl-Schmuckler key detection
- skill management API

_Importance: 3 · Confidence: 1_
