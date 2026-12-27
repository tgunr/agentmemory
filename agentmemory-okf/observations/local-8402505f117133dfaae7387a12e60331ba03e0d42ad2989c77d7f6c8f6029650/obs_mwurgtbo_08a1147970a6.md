---
type: file_edit
title: Patched agentmemory-hermes-integration skill doc
description: Removed compression-metrics note and secret-display directive via skill_manage patch
resource: agentmemory://observation/obs_mwurgtbo_08a1147970a6
tags: ["skill_manage patch", "worker registry corruption", "agentmemory integration", "file_edit"]
timestamp: 2026-11-24T13:59:24.276057+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

The skill_manage patch on agentmemory-hermes-integration trimmed the document: the dual-worker warning survived, while the compression-metrics note and the secret-display directive were dropped. This changes documented guidance around health-metric interpretation and secret redaction expectations.

## Facts
- Skill patched: agentmemory-hermes-integration
- Kept bullet: never run two node dist/index.mjs workers simultaneously; overlapping workers corrupt function registry causing /agentmemory/* 404s; after model swap verify single worker via pgrep -fl, else re-run §11.9 safe restart
- Removed bullet: /health compression metrics are lifetime cumulative; check /tmp/agentmemory.stderr.log for real-time success/fail (Observation compressed vs Failed to parse compression XML)
- Removed section: "Secret display" directive about not redacting secrets with *** in command examples
- Operation succeeded, 1 operation applied

## Concepts
- skill_manage patch
- worker registry corruption
- agentmemory integration

## Files
- `agentmemory-hermes-integration`

_Importance: 5 · Confidence: 1_
