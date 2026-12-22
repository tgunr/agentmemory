---
type: CommandRun
title: Hermes skills grep for urgent and email directory listing
description: Terminal search across ~/.hermes/skills and shared-skills, plus email skill contents
resource: agentmemory://observation/obs_mxxywu67_620defb79c65
tags: ["grep recursive file search", "Hermes skills directory structure", "email skill enumeration", "commandrun"]
timestamp: 2026-12-22T00:30:50.047083+00:00
source: agentmemory
session_id: local-3e8b13d3a599455cbcf8f1d1d650ce3108a3554c50f36a5350cb8893af91f3dc
importance: 4
confidence: 1
---
# Summary

A terminal command searched the Hermes skills directories for files containing "urgent" and listed the email skill folder. The search returned multiple skill files and backup/index files, confirming the presence of urgent-related content across productivity and desktop skills. The email skill directory was also enumerated, showing its sub-skill structure.

## Facts
- Command: grep -ril urgent ~/.hermes/skills ~/.hermes/shared-skills 2>/dev/null | head -20; ls ~/.hermes/skills/email/ 2>/dev/null
- Exit code 0, duration 1179ms, no error
- 12 files matched "urgent", including profile-rail-pulse.md, cron-jobs.json backups, hub index-cache files, email-inbox-triage/SKILL.md, linear.md, airtable.md, daily-brief.md, google-workspace/SKILL.md
- Email skill directory contains: DESCRIPTION.md, email-authentication, email-inbox-triage
- User home directory: /Users/davec/.hermes/
- Task ID: cron:4146a8cc1cca:88aa6dfe7c8f44f19be384a520a28705

## Concepts
- grep recursive file search
- Hermes skills directory structure
- email skill enumeration

## Files
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/references/profile-rail-pulse.md`
- `/Users/davec/.hermes/skills/email/email-inbox-triage/SKILL.md`
- `/Users/davec/.hermes/skills/email/`
- `/Users/davec/.hermes/skills/productivity/productivity-tools/references/linear.md`
- `/Users/davec/.hermes/skills/productivity/productivity-tools/references/airtable.md`
- `/Users/davec/.hermes/skills/productivity/google-workspace/references/daily-brief.md`
- `/Users/davec/.hermes/skills/productivity/google-workspace/SKILL.md`

_Importance: 4 · Confidence: 1_
