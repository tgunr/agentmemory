---
type: discovery
title: skill_view: problem-remedy-kb knowledge base
description: Viewing the problem-remedy-kb skill definition and usage rules
resource: agentmemory://observation/obs_mtd7cxmt_26ccc40744e4
tags: ["knowledge base", "problem remedy tracking", "CNC troubleshooting", "epoxy troubleshooting", "discovery"]
timestamp: 2026-08-28T17:05:18.915389+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 5
confidence: 1
---
# Summary

The agent viewed the problem-remedy-kb skill definition via skill_view. This skill manages a personal problems-and-remedies knowledge base stored as a single markdown file, defining when and how to add new fix entries and how to query existing ones. It matters because the agent is responsible for keeping this reference populated with CNC, epoxy, and other troubleshooting fixes.

## Facts
- Skill name: problem-remedy-kb, version 1.0.0, author davec, license MIT
- Knowledge base file lives at /Volumes/projects/knowledge-base/PROBLEMS-REMEDIES.md
- Entry schema requires Symptom, Cause, Remedy, Prevention, Source, Date added fields
- Category tags include CNC, Epoxy, UV-Printing, Finishing, Materials, Aspire, Software, Safety, Other
- Add entries via write_file (overwrite whole file) or patch (append to final entry's last line)
- Query entries using search_files with problem keyword targeting /Volumes/projects/knowledge-base/

## Concepts
- knowledge base
- problem remedy tracking
- CNC troubleshooting
- epoxy troubleshooting

## Files
- `/Volumes/projects/knowledge-base/PROBLEMS-REMEDIES.md`
- `/Users/davec/.hermes/profiles/cc/skills/productivity/problem-remedy-kb/SKILL.md`

_Importance: 5 · Confidence: 1_
