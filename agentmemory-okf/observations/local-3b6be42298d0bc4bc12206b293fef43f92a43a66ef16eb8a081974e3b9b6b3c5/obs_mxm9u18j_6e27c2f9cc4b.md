---
type: file_edit
title: hermes-desktop: version bump to 1.3.0 plus boot triage docs
description: post_tool_call patch on hermes-desktop (task 0990d70a)
resource: agentmemory://observation/obs_mxm9u18j_6e27c2f9cc4b
tags: ["documentation update", "version bump", "boot troubleshooting", "paste-the-log triage", "gateway introspection", "passive read error", "file_edit"]
timestamp: 2026-12-13T20:03:20.899329+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A patch was applied to hermes-desktop bumping the version to 1.3.0 and inserting extensive troubleshooting documentation. The new content teaches users to separate desktop-owned issues from gateway/update/plugin issues when analyzing slow boots, explains expected vs. real errors in launch logs, and defines a report format for triage. This matters because it changes user-facing support guidance and the product version.

## Facts
- Version changed from 1.2.0 to 1.3.0 in hermes-desktop
- Added section "Diagnosing a slow / failed boot (paste-the-log triage)" covering backend.ready timing, gateway commit skew, update-gate races, fleet version skew, and non-desktop update-log items
- Added section "Introspect the LIVE gateway (decisive for data bugs)"
- Added section "Pitfalls (learned the hard way)" covering passive read errors, assertNotPassiveSpawn, and ExpectedApiNotFound envelope variant
- Operation status: ok, duration: 841 ms, no error

## Concepts
- documentation update
- version bump
- boot troubleshooting
- paste-the-log triage
- gateway introspection
- passive read error

## Files
- `hermes-desktop`

_Importance: 5 · Confidence: 1_
