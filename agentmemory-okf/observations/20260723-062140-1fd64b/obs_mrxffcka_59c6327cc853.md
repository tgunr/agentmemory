---
type: Error
title: skill_manage patch failed: old_string not found in SKILL.md
description: Attempted replace of item 42 in hermes-service-debugging skill
resource: agentmemory://observation/obs_mrxffcka_59c6327cc853
tags: ["skill_manage patch operation", "old_string mismatch error", "agentmemory viewer vs REST port", "Bearer token authentication", "LLM model latency diagnosis", "就诊诊断技能补丁", "error"]
timestamp: 2026-07-23T11:27:07.349988+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 4
confidence: 1
---
# Summary

The skill patch to hermes-service-debugging failed because the old_string (numbered item 42) did not exist; the matching content is already numbered item 43 at line 399. The intended new_string contained two new troubleshooting entries about viewer-vs-REST port confusion and LLM model diagnosis. The patch must be retried using the correct existing string or a different insertion point.

## Facts
- Patch action on SKILL.md with mode=replace failed because old_string did not match
- Intended old_string was "42. **The real root cause of #42 is LLM model latency + an invalid `OPENAI_MODEL`** (2026-07-20)"
- The file actually contains item 43 with the LLM model latency root cause text (line 399), not item 42
- New content added topics: viewer port 3113 returns HTML not JSON, use REST port 3111 with Bearer auth; LLM/model diagnosis walkthrough for mem::compress/mem::summarize latency
- File references cited in new_string: references/viewer-dashboard-stuck-at-zero.md and references/llm-timeout-model-diagnosis.md

## Concepts
- skill_manage patch operation
- old_string mismatch error
- agentmemory viewer vs REST port
- Bearer token authentication
- LLM model latency diagnosis
- 就诊诊断技能补丁

## Files
- `SKILL.md`
- `references/viewer-dashboard-stuck-at-zero.md`
- `references/llm-timeout-model-diagnosis.md`

_Importance: 4 · Confidence: 1_
