---
type: Error
title: Contact search failed for Dave Carlton
description: Search query rejected by ContactsService
resource: agentmemory://observation/obs_mtsrqc3c_b2d9387688cf
tags: ["Contact search", "ContactsService error", "error"]
timestamp: 2026-09-08T14:32:09.135286+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_093027
importance: 3
confidence: 1
---
# Summary

An attempt to search for a contact named "Dave Carlton" failed because the service did not recognize the provided query format as a valid search parameter. This indicates a mismatch between the tool input schema and the underlying ContactsService requirements.

## Facts
- Tool mcp__iMCP__contacts_search was called with query "Dave Carlton"
- Error Domain=ContactsService Code=1
- Error message: "At least one valid search parameter is required"

## Concepts
- Contact search
- ContactsService error

_Importance: 3 · Confidence: 1_
