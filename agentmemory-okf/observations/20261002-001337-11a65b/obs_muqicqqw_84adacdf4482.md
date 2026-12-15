---
type: task
title: Verify tag CRUD, persistence, precedence, and scan-time feedback
description: Verification card for implementation t_5dcb6595
resource: agentmemory://observation/obs_muqicqqw_84adacdf4482
tags: ["CRUD operations", "Tag precedence", "Data persistence", "Sidecar files", "XMP metadata", "Sticky deletions", "API testing", "task"]
timestamp: 2026-10-02T05:13:48.390454+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 9
confidence: 1
---
# Summary

The task is a critical verification mission to falsify claims made in a previous implementation task. It requires manual testing of API endpoints, persistence logic, and precedence rules to ensure no regression or gaps exist in the tag management system.

## Facts
- Implementation is located in commit 44d8d12 on branch feature/classification
- Project directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- Five specific criteria must be independently verified (CRUD, Persistence, Validation, Precedence, Feedback loop)
- Precedence levels: user_confirmed > user_override > user_unvetted > derived
- Deletions must be sticky and suppress re-derived tags
- Sidecar format: <image>.imgtagplus.json; XMP format: <stem>.xmp

## Concepts
- CRUD operations
- Tag precedence
- Data persistence
- Sidecar files
- XMP metadata
- Sticky deletions
- API testing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 9 · Confidence: 1_
