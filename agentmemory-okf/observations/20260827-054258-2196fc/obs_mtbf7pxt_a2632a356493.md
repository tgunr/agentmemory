---
type: decision
title: Clarification on Secret Externalization Scope
description: Defining the plan for removing inline secrets from configuration files
resource: agentmemory://observation/obs_mtbf7pxt_a2632a356493
tags: ["secret externalization", "environment variables", "de-literalization", "config management", "decision"]
timestamp: 2026-08-27T11:09:40.229879+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 7
confidence: 1
---
# Summary

The agent requested clarification on whether to perform a full de-literalization of all 9 config files and duplicate servers into profiles, or a more limited cleanup. This is necessary to ensure no inline secrets remain in the repository while determining the extent of profile modifications.

## Facts
- Configuration consists of 1 global file and 8 profile files (9 total).
- Profiles currently contain literal secrets like AGENTMEMORY_SECRET, CONFLUENCE, JIRA, REDMINE, and DOCMOST tokens.
- Required keys already exist in the git-ignored ~/.hermes/.env file.
- Potential scope includes de-literalizing all 9 files and/or duplicating global servers into specific profiles.

## Concepts
- secret externalization
- environment variables
- de-literalization
- config management

## Files
- `profiles/ai`

_Importance: 7 · Confidence: 1_
