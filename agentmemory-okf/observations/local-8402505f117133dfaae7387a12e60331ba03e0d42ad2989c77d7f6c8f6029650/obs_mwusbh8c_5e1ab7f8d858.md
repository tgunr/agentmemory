---
type: Observation
title: skills_list returned empty agentmemory skill catalog
description: Agent memory skills listing queried with category=agentmemory; zero skills found
resource: agentmemory://observation/obs_mwusbh8c_5e1ab7f8d858
tags: ["skills_list", "agentmemory", "skill catalog", "skill_view", "observation"]
timestamp: 2026-11-24T14:23:14.940068+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 2
confidence: 1
---
# Summary

An agent memory skills listing query for the agentmemory category returned an empty catalog. This means no skill records were currently available to load, so any skill-dependent behavior would need to fall back to other mechanisms or be re-checked later.

## Facts
- Tool call was skills_list with category set to "agentmemory".
- Response reported success: true with skills array empty, categories array empty, and count 0.
- Hint indicates skill_view(name) should be used to see full content, tags, and linked files for a skill.
- Status was ok with no error message; duration_ms 156.
- Task ID 0751993e-1776-48ff-8ed9-bb4ad2f6ae6f and tool call ID call-ed3ed220-2289-42b3-85b1-a22fda5dfea9 were associated with this result.

## Concepts
- skills_list
- agentmemory
- skill catalog
- skill_view

_Importance: 2 · Confidence: 1_
