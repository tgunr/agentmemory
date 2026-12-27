---
type: CommandRun
title: Backed up skill directories and listed archive
description: Created /tmp/skill-collision-backup-20260918 with copies of two skill paths
resource: agentmemory://observation/obs_mu73nq8t_449bee9bbfaa
tags: ["skill backup", "archive listing", "commandrun"]
timestamp: 2026-09-18T15:14:49.370052+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

The command inspected the first five archived skill entries and created a dated backup containing copies of the agentmemory Hermes integration skill and the nested affinity workflows skill. This preserves the current skill directories before potential collision resolution work.

## Facts
- Archive listing showed agentmemory-service-debugging, apple-fm-compression, audiocraft, creative-ideation, and idle-turn-handling
- Backed up ~/.hermes/skills/agentmemory-hermes-integration to /tmp/skill-collision-backup-20260918/
- Backed up ~/.hermes/skills/creative/affinity-workflows/affinity-workflows to /tmp/skill-collision-backup-20260918/affinity-inner
- Backup directory contains affinity-inner and agentmemory-hermes-integration

## Concepts
- skill backup
- archive listing

## Files
- `~/.hermes/skills/.archive/`
- `~/.hermes/skills/agentmemory-hermes-integration`
- `~/.hermes/skills/creative/affinity-workflows/affinity-workflows`
- `/tmp/skill-collision-backup-20260918/`

_Importance: 4 · Confidence: 1_
