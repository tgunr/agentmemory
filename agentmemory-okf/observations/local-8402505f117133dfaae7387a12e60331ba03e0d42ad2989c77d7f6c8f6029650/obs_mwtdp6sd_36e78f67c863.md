---
type: file_edit
title: Skill Management Edit Error
description: Missing 'action' in operation[0] for agentmemory-hermes-integration
resource: agentmemory://observation/obs_mwtdp6sd_36e78f67c863
tags: ["skill management", "file_edit"]
timestamp: 2026-11-23T14:46:14.171280+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 0.9
---
# Summary

The tool 'skill_manage' attempted to edit the 'agentmemory-hermes-integration' skill but failed because the operation lacked the required 'action' field. The error indicates a missing parameter in the PATCH request, preventing the skill's configuration from being updated.

## Facts
- operations[0] missing 'action' field
- tool 'skill_manage' failed to edit skill configuration

## Concepts
- skill management

## Files
- `/path/to/skill.json`

_Importance: 3 · Confidence: 0.9_
