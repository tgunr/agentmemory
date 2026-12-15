---
type: Search
title: Web search for Nextcloud Redmine integration
description: Investigating sync issues between Nextcloud Tasks and Redmine
resource: agentmemory://observation/obs_mvwz4i07_e125aff1fe19
tags: ["CalDAV", "Nextcloud Tasks", "Redmine integration", "ETag synchronization", "search"]
timestamp: 2026-10-31T22:29:36.674558+00:00
source: agentmemory
session_id: local-6015392bac2447fba91c08dcc2b00d0cecfd07ce6940bf233580153a9dd37671
importance: 3
confidence: 1
---
# Summary

The search aimed to identify how Nextcloud Tasks integrates with Redmine and potential causes for sync failures. Findings suggest Nextcloud Tasks relies on CalDAV, while Redmine integration in other tools often requires specific host and token configurations.

## Facts
- Nextcloud Tasks uses the CalDAV protocol for synchronization.
- Supported CalDAV clients include Apple Reminders, Davx5, and Outlook Caldav Synchronizer.
- Redmine is listed as a supported issue provider in Super Productivity via a configuration dialog requiring host URL, token/password, and project/repo ID.
- Potential ETag modification by server-side configuration can cause sync issues in Nextcloud Tasks.

## Concepts
- CalDAV
- Nextcloud Tasks
- Redmine integration
- ETag synchronization

_Importance: 3 · Confidence: 1_
