---
type: CommandRun
title: Query Apple App Store Connect builds via JWT
description: Executed Python script with ES256 JWT to list builds and pre-release versions
resource: agentmemory://observation/obs_mvcvb86o_a95e392c8762
tags: ["Apple App Store Connect API", "JWT authentication", "ES256", "iOS build management", "commandrun"]
timestamp: 2026-10-17T20:47:28.558Z
source: agentmemory
session_id: ses_eb57cea4affec5cqILztKZmbYu
importance: 5
confidence: 1
---
# Summary

A bash command executed a Python script that signed an ES256 JWT with a local private key to authenticate against Apple App Store Connect API v1, then retrieved and printed build and pre-release version details for app 6823997236.

## Facts
- Ran bash command: sleep 420 then Python script using jwt, time, requests
- Authenticated to App Store Connect API v1 with ES256 JWT (kid: A67SDP4QFK, iss: 5f349d4f-8bda-4057-a27b-856d072cc9c0)
- Private key loaded from /Users/davec/Desktop/BoxTap/AuthKey_A67SDP4QFK.p8
- Queried app 6823997236 builds limit 5 and preReleaseVersions limit 5
- Printed build attributes: id, version, processingState, uploadedDate, minOsVersion
- Printed preReleaseVersion attributes: id, version, appStoreState

## Concepts
- Apple App Store Connect API
- JWT authentication
- ES256
- iOS build management

## Files
- `/Users/davec/Desktop/BoxTap/AuthKey_A67SDP4QFK.p8`

_Importance: 5 · Confidence: 1_
