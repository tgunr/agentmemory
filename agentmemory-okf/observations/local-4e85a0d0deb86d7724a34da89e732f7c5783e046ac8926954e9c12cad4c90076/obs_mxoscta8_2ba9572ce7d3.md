---
type: discovery
title: Skill Discovery: project-cnc
description: Inspecting CNC project workspace setup skill
resource: agentmemory://observation/obs_mxoscta8_2ba9572ce7d3
tags: ["CNC project management", "feeds & speeds", "workspace scaffolding", "CAM workflow", "discovery"]
timestamp: 2026-12-15T14:17:22.496412+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 3
confidence: 1
---
# Summary

The user inspected the `project-cnc` skill to understand how it augments a standard project workspace for CNC-specific tasks. This skill provides structured templates for material specs, mounting methods, and machine-specific feeds and speeds.

## Facts
- Skill name: project-cnc
- Path: cnc-cam/project-cnc/SKILL.md
- Purpose: Adds CNC-specific brief sections (feeds & speeds, mounting, tooling) to the `project-new` scaffold.
- Required sequence: Must be run after `project-new`.
- Key additions: Material specs, dimensions, mounting hardware, edge profiles, and feeds & speeds starting points.

## Concepts
- CNC project management
- feeds & speeds
- workspace scaffolding
- CAM workflow

## Files
- `cnc-cam/project-cnc/SKILL.md`

_Importance: 3 · Confidence: 1_
