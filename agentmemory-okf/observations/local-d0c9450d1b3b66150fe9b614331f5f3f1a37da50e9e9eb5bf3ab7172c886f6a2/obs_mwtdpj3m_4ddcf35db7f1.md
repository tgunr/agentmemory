---
type: file_edit
title: AgentMemory Hermes Integration Patch
description: Patch to 'agentmemory-hermes-integration' failed due to description length
resource: agentmemory://observation/obs_mwtdpj3m_4ddcf35db7f1
tags: ["skill description", "file_edit"]
timestamp: 2026-11-23T14:46:30.127638+00:00
source: agentmemory
session_id: local-d0c9450d1b3b66150fe9b614331f5f3f1a37da50e9e9eb5bf3ab7172c886f6a2
importance: 4
confidence: 1
---
# Summary

The patch to the AgentMemory Hermes integration failed because the new description exceeded the 60-character limit for skill indexes. The description was truncated, and the update was aborted. The error message emphasized that the skill body should contain detailed information, not the description itself.

## Facts
- action: patch
- name: agentmemory-hermes-integration
- old_string: description: "Troubleshooting and rules for AgentMemory integration with Hermes Agent — session registration, title sync, secret resolution, and live-instance runtime health diagnostics."
- new_string: description: "Troubleshooting and rules for AgentMemory integration with Hermes Agent — session registration, title sync, secret resolution, upstream sync, native provider model, and live-instance runtime health diagnostics."
- operation: patch

## Concepts
- skill description

## Files
- `/path/to/file`

_Importance: 4 · Confidence: 1_
