---
type: Error
title: Skill lookup failed
description: Attempted to view skill 'productivity/agentmemory-hermes-integration'
resource: agentmemory://observation/obs_mu6yjea1_af999ff9dc86
tags: ["skill discovery", "namespace error", "error"]
timestamp: 2026-09-18T12:51:29.159936+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 2
confidence: 1
---
# Summary

The agent attempted to access a specific skill using a prefixed name, but the system returned a 'not found' error. This indicates the 'productivity/' prefix is likely invalid for the current skill lookup scope.

## Facts
- The skill 'productivity/agentmemory-hermes-integration' does not exist.
- Available skills include 'agentmemory-hermes-integration', 'agents-sdk', and 'hermes-slash-command-dispatch'.
- The error suggests a namespace mismatch or incorrect prefixing.

## Concepts
- skill discovery
- namespace error

_Importance: 2 · Confidence: 1_
