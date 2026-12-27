---
type: Error
title: Memory update rejected: exceeds 4,096 character limit
description: Hermes memory batch write failed at 4,165/4,096 chars
resource: agentmemory://observation/obs_mtbldttq_d36823de8f09
tags: ["memory limit", "Hermes configuration", "BlueBubbles integration removal", "error"]
timestamp: 2026-08-27T14:02:22.906332+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 4
confidence: 1
---
# Summary

A memory batch edit attempted to remove the MCP Router retirement notice and add instructions for permanently removing BlueBubbles integration, but the write failed because total memory would exceed the 4,096 character limit. The user must prune additional entries before the update can succeed.

## Facts
- Batch memory update with 2 operations (remove MCP Router retired entry; add BlueBubbles removal directive) was rejected
- Resulting memory size would be 4,165/4,096 chars; prior usage was 3,658/4,096 chars
- System requires removing or shortening more entries in the same batch before retrying
- BlueBubbles directive: strip BLUEBUBBLES_* env vars from all .env files, remove bluebubbles: block from each config.yaml, enabled:false is insufficient, gateway restart via launchctl required

## Concepts
- memory limit
- Hermes configuration
- BlueBubbles integration removal

_Importance: 4 · Confidence: 1_
