---
type: Error
title: YAML frontmatter parse error in skill creation
description: Failed to create 'hermes-provider-failover' configuration skill
resource: agentmemory://observation/obs_mxnqdydx_dadc54ad2a4d
tags: ["YAML frontmatter", "YAML syntax error", "skill creation", "config management", "error"]
timestamp: 2026-12-14T20:34:30.357519+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 6
confidence: 1
---
# Summary

An attempt to create a new configuration skill 'hermes-provider-failover' failed because the YAML frontmatter description contained unquoted colons, which violates YAML syntax. This prevented the skill from being registered in the system.

## Facts
- The error "mapping values are not allowed here" occurred in the YAML frontmatter.
- The failure point was line 3, column 55 of the provided content.
- The problematic line contained a colon within the description field: "...fallback chain: set fallback_providers..."
- The entire batch was aborted and all touched skills were rolled back.

## Concepts
- YAML frontmatter
- YAML syntax error
- skill creation
- config management

## Files
- `hermes-provider-failover`

_Importance: 6 · Confidence: 1_
