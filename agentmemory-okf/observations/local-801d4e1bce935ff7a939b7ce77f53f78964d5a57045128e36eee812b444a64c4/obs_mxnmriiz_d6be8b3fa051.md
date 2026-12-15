---
type: FileRead
title: Read google-workspace skill reference
description: Loading procedure for daily brief generation
resource: agentmemory://observation/obs_mxnmriiz_d6be8b3fa051
tags: ["daily brief composition", "timezone management", "Gmail search syntax", "bounded actions", "workflow procedure", "fileread"]
timestamp: 2026-12-14T18:53:04.523053+00:00
source: agentmemory
session_id: local-801d4e1bce935ff7a939b7ce77f53f78964d5a57045128e36eee812b444a64c4
importance: 5
confidence: 1
---
# Summary

The system retrieved the procedural documentation for the 'google-workspace' skill. This document outlines the exact workflow for generating a daily brief from Gmail and Google Calendar, emphasizing timezone accuracy and the need for user approval before any mutations.

## Facts
- The reference file is references/daily-brief.md
- The procedure involves 6 steps: resolve identity/timezone, fetch calendar, fetch Gmail threads, link mail to meetings, build brief, and offer actions
- Critical requirement: use explicit half-open windows [day_start, next_day_start) for time filtering
- Constraint: Do not mutate (create/edit) anything without explicit presentation and approval
- Common pitfall: Mixing account timezone with machine timezone

## Concepts
- daily brief composition
- timezone management
- Gmail search syntax
- bounded actions
- workflow procedure

## Files
- `references/daily-brief.md`

_Importance: 5 · Confidence: 1_
