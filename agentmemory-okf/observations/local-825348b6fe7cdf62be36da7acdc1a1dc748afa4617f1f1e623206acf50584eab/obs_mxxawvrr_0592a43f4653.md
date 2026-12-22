---
type: CommandRun
title: BrainLaunch childEnvironment and owner token authentication
description: grep of app/Sources/FreefallCore/BrainLaunch.swift revealing env setup and HMAC proof mechanism
resource: agentmemory://observation/obs_mxxawvrr_0592a43f4653
tags: ["environment variable injection", "owner token authentication", "HMAC-SHA256", "CSPRNG", "session.create handshake", "commandrun"]
timestamp: 2026-12-21T13:19:01.335727+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 6
confidence: 1
---
# Summary

A terminal grep extracted Swift code from BrainLaunch.swift showing how the app builds a child environment for the brain and authenticates via owner tokens. The mechanism uses a per-launch CSPRNG-generated token, HMAC-SHA256 proofs with role-specific labels, and memory-only token handling to prevent replay attacks between app and brain.

## Facts
- childEnvironment(base:keys:ownerToken:) filters out inherited API key envs, removes ownerTokenEnv, adds given keys, sets FREEFALL_APP_KEYS, FREEFALL_EXIT_WITH_APP=1, PYTHONUNBUFFERED=1
- ownerTokenEnv is FREEFALL_OWNER_TOKEN; the brain reads it once at start and removes it from its environment
- newOwnerToken() generates 32 random bytes as hex using SystemRandomNumberGenerator (CSPRNG); kept in memory only
- OwnerRole enum has app ("freefall owner app") and brain ("freefall owner brain") cases to prevent proof replay
- ownerProof(token:role:nonce:) computes hex HMAC-SHA256(token, role + nonce); app sends fresh nonce and proof in session.create

## Concepts
- environment variable injection
- owner token authentication
- HMAC-SHA256
- CSPRNG
- session.create handshake

## Files
- `app/Sources/FreefallCore/BrainLaunch.swift`

_Importance: 6 · Confidence: 1_
