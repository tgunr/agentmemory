---
type: Error
title: skill_view failed: empty skill name not found
description: Tool call returned error while attempting to view a skill for path software-development/carltoncrafted-website
resource: agentmemory://observation/obs_mxm1rjjz_f489c076212a
tags: ["skill_view", "skill not found error", "available skills list", "error"]
timestamp: 2026-12-13T16:17:27.743351+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 2
confidence: 1
---
# Summary

A skill_view tool call was made with an empty skill name against the path software-development/carltoncrafted-website, resulting in an error because no skill was specified. The response enumerated all currently available skills and hinted to use skills_list for discovery. No file was modified; this was a failed lookup.

## Facts
- tool_name: skill_view
- tool_input file_path: software-development/carltoncrafted-website
- error_message: Skill '' not found.
- is_error: true, status: error, duration_ms: 109
- task_id: 10bcee23-e6f6-4331-a915-80cf1c4a7e6a
- tool_call_id: call_01a27031e3a97241a8916bde
- 22 available skills listed, including api-key-testing, cloudflare-one-migrations, diy, durable-objects, voipms-sms, and others
- hint suggests using skills_list to see all available skills

## Concepts
- skill_view
- skill not found error
- available skills list

## Files
- `software-development/carltoncrafted-website`

_Importance: 2 · Confidence: 1_
