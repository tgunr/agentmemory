---
type: file_edit
title: Update self-hosted-services documentation
description: Adding Nextcloud app password and Deck REST API details
resource: agentmemory://observation/obs_mxo7zrln_dd8fac03c1ee
tags: ["Nextcloud app passwords", "Deck REST API", "OCS-APIRequest header", "RESTful API destructive updates", "UTC timezone handling", "file_edit"]
timestamp: 2026-12-15T04:47:21.467435+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The documentation for self-hosted services was updated to include technical specifics for Nextcloud authentication and Deck API usage. This includes critical warnings about destructive PUT operations and UTC timezone handling.

## Facts
- Nextcloud app passwords should be created via `occ user:auth-tokens:add` for scripts/cron.
- Deck REST API requires Basic auth plus the `OCS-APIRequest: true` header.
- Deck `PUT` requests for cards are destructive/replacements; partial updates return HTTP 400.
- Deck `duedate` is in UTC format; requires timezone conversion to avoid date offsets.

## Concepts
- Nextcloud app passwords
- Deck REST API
- OCS-APIRequest header
- RESTful API destructive updates
- UTC timezone handling

## Files
- `self-hosted-services`

_Importance: 5 · Confidence: 1_
