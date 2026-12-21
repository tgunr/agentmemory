---
type: FileRead
title: Loaded project-cnc skill: CNC workspace brief add-on
description: Skill read for setting up a CNC project workspace on top of project-workspace-setup
resource: agentmemory://observation/obs_mwnh3gys_7b00e8bdc904
tags: ["CNC project workspace setup", "feeds and speeds", "project brief", "V-carving", "toolpaths", "skill composition", "fileread"]
timestamp: 2026-11-19T11:34:42.334412+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 4
confidence: 1
---
# Summary

Retrieved the project-cnc skill, which is an add-on that runs after the generic project-workspace-setup scaffold to populate CNC-specific sections of notes/brief.md (specs, open questions, feeds & speeds starting points). It delegates SFM/chip-load data to feeds-speeds-calculator and cnc-tooling-guide and CAM procedures to vectric-cam. No environment variables or credentials required.

## Facts
- Skill name: project-cnc, version 1.0.0, readiness_status: available, setup_needed: false
- Must be run AFTER the project-workspace-setup skill, which handles registry entry, directory creation, and the generic brief
- This skill only adds CNC-specific content to notes/brief.md
- Applies to plaques, signs, furniture, hybrid UV+CNC, resin+CNC, and functional parts
- CNC Specs bullets: material + thickness, dimensions, finish/coating (paint, clear coat, epoxy/resin), hardware/mounting (keyhole, french cleat, stand-off, hanging wire)
- CNC Open Questions checklist: material thickness, edge profile (sharp/chamfer/rounded), mounting method, clear coat/protective finish, artwork/source files supplied or designed, registration between CNC features and print/engraving
- Adds a "Feeds & Speeds (Starting Points)" section covering surfacing/facing, profile/contour cuts, V-carving, and pocket clearing
- Optional work/ subdivision: work/toolpaths/ and work/design/
- Related skills: project-workspace-setup, vectric-cam, feeds-speeds-calculator, cnc-tooling-guide, cnc-materials-database, epoxy-cnc-workflow
- Skill path: cnc-cam/project-cnc/SKILL.md in /Users/davec/.hermes/skills/cnc-cam/project-cnc

## Concepts
- CNC project workspace setup
- feeds and speeds
- project brief
- V-carving
- toolpaths
- skill composition

## Files
- `/Users/davec/.hermes/skills/cnc-cam/project-cnc/SKILL.md`

_Importance: 4 · Confidence: 1_
