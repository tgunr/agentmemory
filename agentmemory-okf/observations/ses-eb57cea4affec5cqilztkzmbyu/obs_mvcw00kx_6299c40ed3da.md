---
type: CommandRun
title: Apple App Store Connect beta cleanup via API
description: Python script authenticated with API key performs TestFlight resource teardown
resource: agentmemory://observation/obs_mvcw00kx_6299c40ed3da
tags: ["App Store Connect API", "TestFlight beta testing", "JWT authentication ES256", "API resource cleanup/teardown", "commandrun"]
timestamp: 2026-10-17T21:06:45.103Z
source: agentmemory
session_id: ses_eb57cea4affec5cqILztKZmbYu
importance: 5
confidence: 1
---
# Summary

A bash command executed a Python script that authenticates to the Apple App Store Connect API using an ES256-signed JWT and performs cleanup of TestFlight beta testing resources. The script withdraws a beta review submission, removes a build from an external testing group, deletes two external testers, and removes the external group entirely, effectively tearing down the beta test configuration.

## Facts
- JWT token generated with ES256 algorithm using private key /Users/davec/Desktop/BoxTap/AuthKey_A67SDP4QFK.p8, KID A67SDP4QFK, ISS 5f349d4f-8bda-4057-a27b-856d072cc9c0
- Withdrew beta review submission for build 19ea78a4-0c22-4b09-9543-469a31078e3f via DELETE /v1/betaAppReviewSubmissions/{id}
- Removed build from external beta group a50ca9a3-13f0-4c4e-be53-ca881057dbda via DELETE /v1/betaGroups/{id}/relationships/builds
- Deleted two external testers: fab6a14d-5857-4b95-bba9-95b4587ae9a8 and 7267ea5b-cb5b-485c-bd2a-962bfc272ec0
- Deleted external beta group a50ca9a3-13f0-4c4e-be53-ca881057dbda via DELETE /v1/betaGroups/{id}
- All requests target https://api.appstoreconnect.apple.com/v1 with Bearer JWT authorization

## Concepts
- App Store Connect API
- TestFlight beta testing
- JWT authentication ES256
- API resource cleanup/teardown

## Files
- `/Users/davec/Desktop/BoxTap/AuthKey_A67SDP4QFK.p8`

_Importance: 5 · Confidence: 1_
