---
type: CommandRun
title: Curator patch refused for user-owned skill 'productivity-tools'
description: skill_manage post_tool_call hook attempted an autonomous patch that was rejected
resource: agentmemory://observation/obs_mtk8qs4p_8f5bc33c60b8
tags: ["skill management", "curator patch", "user-owned skills", "autonomous curation", "commandrun"]
timestamp: 2026-09-02T15:18:27.813522+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 4
confidence: 1
---
# Summary

A curator attempted to patch the 'productivity-tools' skill to replace email search documentation with structured-query guidance (himalaya field operators, bare-keyword errors, Apple Mail V10 fallback). The patch was refused because the skill is user-owned (created_by=None) and autonomous curation does not modify such skills. The user must explicitly adopt the skill before curator patches are allowed.

## Facts
- Action: patch on skill 'productivity-tools'
- Error: skill is not curator-managed (created_by=None)
- User-owned skills are off-limits to autonomous curation
- Suggested fix: run `hermes curator adopt productivity-tools` to opt the skill in
- The patch content updated email search docs covering himalaya envelope list field operators and Apple Mail on-disk fallback via grep/Python email module

## Concepts
- skill management
- curator patch
- user-owned skills
- autonomous curation

## Files
- `productivity-tools`

_Importance: 4 · Confidence: 1_
