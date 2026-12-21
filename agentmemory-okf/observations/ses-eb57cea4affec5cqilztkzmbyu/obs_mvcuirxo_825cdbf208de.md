---
type: CommandRun
title: Apple Store Connect build and version query via JWT
description: Python script ascicon.py authenticates with App Store Connect API using ES256 JWT
resource: agentmemory://observation/obs_mvcuirxo_825cdbf208de
tags: ["Apple Store Connect API", "JWT ES256 authentication", "iOS build management", "commandrun"]
timestamp: 2026-10-17T20:25:21.129Z
source: agentmemory
session_id: ses_eb57cea4affec5cqILztKZmbYu
importance: 5
confidence: 1
---
# Summary

A Python script was written to /tmp/ascicon.py and executed to inspect iOS builds and App Store Connect versions. It authenticates using an App Store Connect API key via ES256 JWT, then fetches build metadata, app store versions, and the build linked to a specific app store version (0.1.0). This matters because it interacts with production app distribution data and reads a private signing key from disk.

## Facts
- Script /tmp/ascicon.py created and executed to query Apple App Store Connect API
- Authentication uses JWT with ES256 algorithm, Key ID A67SDP4QFK, issuer 5f349d4f-8bda-4057-a27b-856d072cc9c0
- Private key read from local .p8 file; token audience appstoreconnect-v1, expiry 1200 seconds
- Queried /v1/apps/6823997236/builds with limit 5 and buildBetaDetail include
- Queried /v1/apps/6823997236/appStoreVersions with limit 3 and build include
- Queried specific appStoreVersion 886d8658-d805-4a13-9c4d-2f82f21de5d4/build to check linked build for version 0.1.0

## Concepts
- Apple Store Connect API
- JWT ES256 authentication
- iOS build management

## Files
- `/tmp/ascicon.py`

_Importance: 5 · Confidence: 1_
