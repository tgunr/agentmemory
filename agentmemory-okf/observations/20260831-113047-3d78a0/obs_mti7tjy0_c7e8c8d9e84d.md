---
type: CommandRun
title: Fetched Abacus.ai audit log export and settings documentation
description: Downloaded and stripped HTML from abacus.ai help pages via curl and Python
resource: agentmemory://observation/obs_mti7tjy0_c7e8c8d9e84d
tags: ["audit log export", "SIEM integration", "JSON event envelope", "Abacus.ai developer platform", "commandrun"]
timestamp: 2026-09-01T05:17:05.202214+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

Ran a terminal command that fetched two Abacus.ai developer-platform help pages (audit log export and settings/permissions) with curl, stored them as /tmp/ale.html and /tmp/sap.html, then used Python to strip scripts, styles, and HTML tags and print the cleaned text. Both requests returned HTTP 200. The extracted documentation details the audit log export feature: hourly JSON deliveries to customer storage or SIEM, Enterprise-only access, event envelope format, included and excluded event types, and re-delivery policy.

## Facts
- HTTP GET to https://abacus.ai/help/developer-platform/audit-log-export returned 200 and saved to /tmp/ale.html
- HTTP GET to https://abacus.ai/help/developer-platform/settings-and-permissions returned 200 and saved to /tmp/sap.html
- Audit Log Export is available on Enterprise plans, organization administrators only, configured under Setting and Permissions → Audit Logs
- Deliveries are single JSON files per previous clock hour to destinations: Abacus managed storage, S3/GS/Azure bucket, Splunk HEC, or email attachment; up to 24 hours of history re-deliverable
- Included events: admin actions (members, permissions, API keys, secrets, connectors, org settings), successful sign-ins with user and IP, conversation creation/deletion, assistant turns, ChatLLM project creation
- Record envelope fields: requestId, userId (hashed)/userEmail, timestamp UTC, requestSource.ipAddress, externalServiceActions with serviceName, actionType (create/modify/delete/start/stop/share/hide/login), actionSource (ui/api/cli/system), actionTargets
- Excluded: failed sign-ins, sign-outs, change detail/previous values, read access; credential values are never exported, object IDs are hashed and consistent across exports

## Concepts
- audit log export
- SIEM integration
- JSON event envelope
- Abacus.ai developer platform

## Files
- `/tmp/ale.html`
- `/tmp/sap.html`

_Importance: 5 · Confidence: 1_
