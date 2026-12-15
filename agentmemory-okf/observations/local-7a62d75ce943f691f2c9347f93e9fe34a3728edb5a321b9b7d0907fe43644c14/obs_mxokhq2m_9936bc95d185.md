---
type: discovery
title: Skill Discovery: project-cnc
description: Inspection of CNC project workspace setup skill
resource: agentmemory://observation/obs_mxokhq2m_9936bc95d185
tags: ["CNC workflow", "project scaffolding", "feeds & speeds", "project-new", "discovery"]
timestamp: 2026-12-15T10:37:14.686751+00:00
source: agentmemory
session_id: local-7a62d75ce943f691f2c9347f93e9fe34a3728edb5a321b9b7d0907fe43644c14
importance: 3
confidence: 1
---
# Summary

The user inspected the `project-cnc` skill to understand how it augments a standard project workspace for CNC manufacturing. It provides specific templates for feeds & speeds, material specs, and mounting requirements.

## Facts
- Skill name: project-cnc
- Purpose: Adds CNC-specific brief sections (feeds & speeds, mounting, tooling) to a project scaffold.
- Prerequisite: Must be run after `project-new`.
- Modifies: `notes/brief.md` with material, dimensions, finish, hardware, and CNC open questions.
- Skill location: /Users/davec/.hermes/profiles/free/skills/cnc-cam/project-cnc

## Concepts
- CNC workflow
- project scaffolding
- feeds & speeds
- project-new

## Files
- `cnc-cam/project-cnc/SKILL.md`

_Importance: 3 · Confidence: 1_
