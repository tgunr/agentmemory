---
type: discovery
title: Skill Discovery: project-cnc
description: Detailed specification for CNC project workspace setup
resource: agentmemory://observation/obs_mwnd7kwn_6dadf778bf12
tags: ["CNC project management", "feeds and speeds", "workspace scaffolding", "CAM workflow", "discovery"]
timestamp: 2026-11-19T09:45:55.603290+00:00
source: agentmemory
session_id: local-9086060240d8a6c2ea24f922ba6710d50b39561ac4a77fb0605228ca72e7552e
importance: 5
confidence: 1
---
# Summary

The user inspected the `project-cnc` skill definition. This skill is designed to extend a generic project workspace with CNC-specific requirements like feeds and speeds, mounting methods, and material thickness specs.

## Facts
- The skill `project-cnc` is an add-on to `project-workspace-setup`.
- It adds specific sections to `notes/brief.md`: CNC Specifications, CNC Open Questions, and Feeds & Speeds (Starting Points).
- It suggests subdividing the `work/` directory into `work/toolpaths/` and `work/design/`.
- Dependencies include `project-workspace-setup`, `vectric-cam`, and various CNC calculation/guide skills.

## Concepts
- CNC project management
- feeds and speeds
- workspace scaffolding
- CAM workflow

## Files
- `cnc-cam/project-cnc/SKILL.md`

_Importance: 5 · Confidence: 1_
