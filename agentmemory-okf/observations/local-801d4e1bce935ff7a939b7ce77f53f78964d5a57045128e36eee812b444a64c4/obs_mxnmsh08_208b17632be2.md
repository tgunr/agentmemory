---
type: discovery
title: GitGuardian Security Alert Detected
description: Email notification regarding a secret leak
resource: agentmemory://observation/obs_mxnmsh08_208b17632be2
tags: ["secret detection", "security alert", "GitGuardian", "credential leak", "discovery"]
timestamp: 2026-12-14T18:53:49.208067+00:00
source: agentmemory
session_id: local-801d4e1bce935ff7a939b7ce77f53f78964d5a57045128e36eee812b444a64c4
importance: 9
confidence: 1
---
# Summary

A security alert from GitGuardian indicates that a secret has been detected within the tgunr/hermes-agent repository. This requires immediate investigation to identify and revoke the exposed credential.

## Facts
- GitGuardian sent a security alert to davec@mac.com
- The alert concerns a detected secret in the repository 'tgunr/hermes-agent'
- The notification was retrieved via the himalaya CLI tool

## Concepts
- secret detection
- security alert
- GitGuardian
- credential leak

## Files
- `tgunr/hermes-agent`

_Importance: 9 · Confidence: 1_
