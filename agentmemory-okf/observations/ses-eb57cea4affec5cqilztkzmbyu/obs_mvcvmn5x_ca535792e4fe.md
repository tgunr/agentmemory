---
type: CommandRun
title: Expire App Store Connect build via API
description: POST / v1 PATCH build marked expired using JWT ES256 auth
resource: agentmemory://observation/obs_mvcvmn5x_ca535792e4fe
tags: ["App Store Connect API", "JWT authentication", "ES256 signing", "build expiration", "CI/CD automation", "commandrun"]
timestamp: 2026-10-17T20:56:21.187Z
source: agentmemory
session_id: ses_eb57cea4affec5cqILztKZmbYu
importance: 6
confidence: 1
---
# Summary

A bash command ran a Python script that authenticated to App Store Connect with an ES256 JWT and marked a specific build as expired via the PATCH builds endpoint. This is an automated build lifecycle operation, likely part of CI/CD or release management, that removes a build from availability on App Store Connect.

## Facts
- Executed Python script using requests to call Apple App Store Connect API v1
- JWT signed with ES256 algorithm, Key ID A67SDP4QFK, Issuer 5f349d4f-8bda-4057-a27b-856d072cc9c0
- Private key loaded from /Users/davec/Desktop/BoxTap/AuthKey_A67SDP4QFK.p8
- PATCH request sent to https://api.appstoreconnect.apple.com/v1/builds/425805c8-e3ae-4ca8-a422-1cd7e6201446
- Request body set attributes.expired to true for build ID 425805c8-e3ae-4ca8-a422-1cd7e6201446

## Concepts
- App Store Connect API
- JWT authentication
- ES256 signing
- build expiration
- CI/CD automation

## Files
- `/Users/davec/Desktop/BoxTap/AuthKey_A67SDP4QFK.p8`
- `https://api.appstoreconnect.apple.com/v1/builds/425805c8-e3ae-4ca8-a422-1cd7e6201446`

_Importance: 6 · Confidence: 1_
