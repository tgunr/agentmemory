---
type: CommandRun
title: Apple App Store Connect API exploration script executed
description: Python script ascnext.py queried builds, beta groups, versions, and review details via JWT
resource: agentmemory://observation/obs_mvcu9k0j_0c66987c76cf
tags: ["Apple App Store Connect API", "JWT authentication", "ES256 signing", "commandrun"]
timestamp: 2026-10-17T20:18:10.960Z
source: agentmemory
session_id: ses_eb57cea4affec5cqILztKZmbYu
importance: 5
confidence: 1
---
# Summary

A Python script was written to /tmp/ascnext.py and run to explore an iOS app's App Store Connect metadata. It authenticates using an ES256 JWT signed with an App Store Connect private key, then fetches builds, beta tester groups, store versions with localizations and screenshot counts, beta review contact details, and app info localizations including privacy policy URLs.

## Facts
- Script created at /tmp/ascnext.py and executed with python3
- Uses ES256 JWT with KID A67SDP4QFK and issuer 5f349d4f-8bda-4057-a27b-856d072cc9c0
- AuthKey loaded from /Users/davec/Desktop/BoxTap/AuthKey_A67SDP4QFK.p8
- Target App Store Connect app ID: 6823997236
- Queries endpoints: /apps/{id}/builds, /betaGroups, /appStoreVersions, /appStoreVersionLocalizations, /appScreenshotSets, /betaAppReviewDetails, /appInfos, /appInfoLocalizations

## Concepts
- Apple App Store Connect API
- JWT authentication
- ES256 signing

## Files
- `/tmp/ascnext.py`

_Importance: 5 · Confidence: 1_
