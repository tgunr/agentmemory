---
type: CommandRun
title: skill_manage patch failed for email-dns-auth
description: SKILL.md content not loaded in review turn; read-before-write required
resource: agentmemory://observation/obs_mxm9tmoz_c18a700ed400
tags: ["read-before-write", "skill management", "SKILL.md curation", "commandrun"]
timestamp: 2026-12-13T20:03:02.051521+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 5
confidence: 1
---
# Summary

A skill_manage patch operation targeting the 'email-dns-auth' skill failed because the curator requires the current SKILL.md content to be loaded before writing in this review turn. The batch was aborted and all changes rolled back. The caller must invoke skill_view to load the file, then retry the patch with the content returned by that view.

## Facts
- Tool: skill_manage, operation: patch on skill 'email-dns-auth'
- Error: Refusing background curator patch; current SKILL.md content not loaded in this review turn
- Required remediation: Call skill_view(name) for SKILL.md, then retry write using returned content
- Status: error; batch aborted, all touched skills rolled back; _read_before_write_required: true
- Patch adds version, author, license, metadata.hermes.tags to SKILL.md metadata header

## Concepts
- read-before-write
- skill management
- SKILL.md curation

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
