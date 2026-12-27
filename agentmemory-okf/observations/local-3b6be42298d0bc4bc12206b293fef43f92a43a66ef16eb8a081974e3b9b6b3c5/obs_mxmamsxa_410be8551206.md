---
type: CommandRun
title: Blocked hermes gateway restart command in unattended turn
description: Command flagged dangerous; no user present to approve
resource: agentmemory://observation/obs_mxmamsxa_410be8551206
tags: ["hermes gateway", "dangerous command approval", "unattended mode", "commandrun"]
timestamp: 2026-12-13T20:25:43.150343+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal command querying hermes gateway help was blocked by the safety system because it matched the dangerous stop/restart gateway pattern. The unattended turn lacked a user to approve, so the command never executed. To allow such commands unattended, approvals.unattended_mode must be set to approve in config.yaml.

## Facts
- Command attempted: hermes gateway restart --help and hermes gateway --help
- Blocked because it matches stop/restart hermes gateway pattern, which kills running agents
- Turn originated from a background process notification, so no user was present to approve
- Suggested remedy: set approvals.unattended_mode: approve in config.yaml

## Concepts
- hermes gateway
- dangerous command approval
- unattended mode

_Importance: 4 · Confidence: 1_
