---
type: file_write
title: Create Hermes Agent Persona
description: Initializing core persona and operational rules
resource: agentmemory://observation/obs_muwe2qnn_a8f3ba73c4c3
tags: ["Agent Persona", "Operational Rules", "Samba mount limitations", "SwiftPM build path workaround", "Token discipline", "file_write"]
timestamp: 2026-10-06T08:00:40.305337+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 9
confidence: 1
---
# Summary

The agent's core identity and operational constraints were written to SOUL.md. This file serves as the primary directive for communication style, filesystem handling (especially regarding Samba mounts), and efficiency protocols.

## Facts
- Persona defines a direct, concise communication style with no filler or narration.
- Enforces use of /tmp for all temporary files and verification scripts.
- Identifies SwiftPM failure on SAMBA mount (/Volumes/davec) and provides workaround: use --build-path /tmp/ or move to local SSD.
- Establishes token discipline: batching reads, avoiding re-reads, and minimizing tool narration.

## Concepts
- Agent Persona
- Operational Rules
- Samba mount limitations
- SwiftPM build path workaround
- Token discipline

## Files
- `/Users/davec/.hermes/SOUL.md`

_Importance: 9 · Confidence: 1_
