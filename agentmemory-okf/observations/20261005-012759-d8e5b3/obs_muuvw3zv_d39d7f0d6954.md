---
type: CommandRun
title: Skill name duplication audit across two directories
description: Python script scanned SKILL.md files in /Users/davec/.hermes/skills and /Volumes/alpha/sources/hermes-knowledge/skills
resource: agentmemory://observation/obs_muuvw3zv_d39d7f0d6954
tags: ["skill registry deduplication", "duplicated skill names", "SKILL.md metadata parsing", "commandrun"]
timestamp: 2026-10-05T06:43:51.736643+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

A Python script was executed to scan two skill directories recursively for SKILL.md files, extract each skill's name, and report duplicates. It found 142 distinct skill names with 23 names appearing in multiple locations, indicating redundant skill definitions that may need consolidation.

## Facts
- 142 distinct skill names found across both directories
- 23 skill names are duplicated across directories
- file-organizer, mcp-builder, and skill-creator each have 3 copies
- 20 other skills have exactly 2 copies each
- Script extracted 'name:' field from first 600 bytes of each SKILL.md

## Concepts
- skill registry deduplication
- duplicated skill names
- SKILL.md metadata parsing

## Files
- `/Users/davec/.hermes/skills`
- `/Volumes/alpha/sources/hermes-knowledge/skills`

_Importance: 5 · Confidence: 1_
