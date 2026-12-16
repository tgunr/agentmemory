---
type: Error
title: Skill creation failed: description too long
description: Attempted to create 'hermes-sidebar-project-scoping' skill
resource: agentmemory://observation/obs_msacu9ha_94a582e90b70
tags: ["skill management", "routing signal", "project scope mismatch", "error"]
timestamp: 2026-08-01T12:35:44.557401+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 4
confidence: 1
---
# Summary

The agent attempted to register a new debugging skill for project scoping issues, but the operation was rejected because the description was too verbose for the skill management system's constraints.

## Facts
- The skill creation failed because the description (274 chars) exceeded the 60-character system limit.
- Long descriptions are truncated by the skill index, destroying routing signals.
- The intended skill was designed to debug project scope mismatches in the Hermes sidebar.

## Concepts
- skill management
- routing signal
- project scope mismatch

_Importance: 4 · Confidence: 1_
