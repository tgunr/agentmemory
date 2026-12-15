---
type: Search
title: Search for 'urgency' and 'classifier' in system files
description: Searching skill definitions, cron jobs, and knowledge files
resource: agentmemory://observation/obs_mxog0ace_9c4ee8429a19
tags: ["urgency classifier", "email triage", "cron jobs", "urgency language", "urgency 紧急度", "search"]
timestamp: 2026-12-15T08:31:42.686744+00:00
source: agentmemory
session_id: local-1aea634bef6d505f9a6600cfa40b67eca30afa11bf28c863e9ae162d558cf0f0
importance: 5
confidence: 1
---
# Summary

The user performed a broad search for 'urgency' and 'classifier' to understand how the system handles time-sensitive information. The results reveal an email inbox triage mechanism that relies on an urgency classifier to filter messages.

## Facts
- Found references to an 'urgency classifier' in several email triage cron job backups.
- The email triage prompt uses the classifier to score candidates for surfacing based on urgency criteria (e.g., 'needs a reply today', 'mentions a deadline').
- A skill definition for 'meeting-action-items' warns against 'Inventing deadlines from urgency language'.
- The search returned results from ~/.hermes/skills, ~/.hermes/cron, and ~/sources/hermes-knowledge/skills.

## Concepts
- urgency classifier
- email triage
- cron jobs
- urgency language
- urgency 紧急度

## Files
- `~/.hermes/skills/.archive/meeting-action-items/SKILL.md`
- `~/.hermes/skills/.curator_backups/2026-09-18T16-29-33Z/cron-jobs.json`
- `~/.hermes/skills/creative/creative-ideation/references/methods/premortem-and-inversion.md`
- `~/.hermes/skills/.hub/index-cache/clawhub_catalog_v1.json`

_Importance: 5 · Confidence: 1_
