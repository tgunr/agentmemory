---
type: CommandRun
title: skills_list query returned empty results
description: Integration category skill lookup with no matches
resource: agentmemory://observation/obs_mxym01zl_d510b1fbf03b
tags: ["skills_list", "integration category", "skill registry", "commandrun"]
timestamp: 2026-12-22T11:17:11.313751+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 2
confidence: 1
---
# Summary

A skills_list call filtered by the integration category returned zero results, indicating no registered skills exist in that category. The call completed successfully in 1.3 seconds with no errors.

## Facts
- Tool: skills_list with input category: integration
- Result: success true, count 0, skills empty array, categories empty array
- Duration: 1311 ms, status ok, no error
- Hint: Use skill_view(name) to see full content, tags, and linked files

## Concepts
- skills_list
- integration category
- skill registry

_Importance: 2 · Confidence: 1_
