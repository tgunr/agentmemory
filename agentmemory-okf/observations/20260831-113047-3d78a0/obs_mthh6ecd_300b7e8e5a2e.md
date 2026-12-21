---
type: Error
title: skill_manage patch rejected: read-before-write guard on api-access SKILL.md
description: Background curator patch refused because SKILL.md was not loaded this review turn
resource: agentmemory://observation/obs_mthh6ecd_300b7e8e5a2e
tags: ["skill_manage patch", "read-before-write guard", "SKILL.md editing", "background curator", "API key testing workflow", "Hermes skill management", "error"]
timestamp: 2026-08-31T16:51:14.841472+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 4
confidence: 1
---
# Summary

The background curator attempted to patch the api-access skill's SKILL.md to add a "## When to Use" section, but the write was rejected by a read-before-write safety guard because the file content had not been loaded during the current review turn. No change was applied. To proceed, the agent must first call skill_view("api-access") and then reissue the patch based on the freshly returned content.

## Facts
- Action: patch on skill "api-access" via skill_manage
- Intended change: insert a "## When to Use" section before the existing "## General workflow for testing a provider key" heading
- New section text covers: testing an API key, wiring a new third-party provider into Hermes or a script, interpreting provider API errors (403/404/auth failures), and checking references/ first for already-verified providers
- Error: "Refusing background curator patch for skill 'api-access': the current SKILL.md content has not been loaded in this review turn"
- Error flag: _read_before_write_required = true
- Remedy stated: call skill_view(name) for SKILL.md (or skill_view(name, file_path=...) for a supporting file), then retry the write using the just-returned content

## Concepts
- skill_manage patch
- read-before-write guard
- SKILL.md editing
- background curator
- API key testing workflow
- Hermes skill management

## Files
- `SKILL.md`

_Importance: 4 · Confidence: 1_
