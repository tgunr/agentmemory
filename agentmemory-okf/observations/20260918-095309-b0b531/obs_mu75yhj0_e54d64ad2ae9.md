---
type: CommandRun
title: Remote Hermes skills list filtered for AI agent skills
description: SSH to davec@10.1.2.1 listing hermes skills
resource: agentmemory://observation/obs_mu75yhj0_e54d64ad2ae9
tags: ["hermes skills", "SSH remote execution", "autonomous-ai-agents", "commandrun"]
timestamp: 2026-09-18T16:19:10.521837+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 3
confidence: 1
---
# Summary

A filtered Hermes skills inventory was retrieved over SSH from remote host 10.1.2.1. The query matched eight skills, all belonging to the autonomous-ai-agents category and currently enabled, with most running locally and one builtin. Results were captured to /tmp/pve-hermes.txt for review.

## Facts
- SSH connection to davec@10.1.2.1 using BatchMode=yes
- Command ran: hermes skills list | grep -iE "cnc-cam|vectric|research|creative|autonomous"
- Output saved to /tmp/pve-hermes.txt
- 8 matching skills found, all under category autonomous-ai-agents
- Skills: agentmemory-hermes, cross-gateway-skills, hermes-agent, hermes-desktop-cust..., hermes-multi-host-s..., hermes-webui, mcp-router-guide, merge-reconciler
- 7 skills are local type, 1 skill (hermes-agent) is builtin type
- All 8 skills are enabled
- Exit code 0, no errors

## Concepts
- hermes skills
- SSH remote execution
- autonomous-ai-agents

## Files
- `/tmp/pve-hermes.txt`

_Importance: 3 · Confidence: 1_
