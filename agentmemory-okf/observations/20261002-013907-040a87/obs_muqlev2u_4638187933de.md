---
type: discovery
title: Session Data Discovery via SQLite
description: Locating and inspecting specific session ID in Hermes profiles
resource: agentmemory://observation/obs_muqlev2u_4638187933de
tags: ["sqlite schema inspection", "session management", "token usage tracking", "profile-based storage", "discovery"]
timestamp: 2026-10-02T06:39:26.164255+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 5
confidence: 1
---
# Summary

Executed a Python script to scan Hermes profile directories for a specific session ID. Successfully located the session in the 'cc' profile and extracted its full metadata schema and current state.

## Facts
- Session ID 20261002_011838_908e51 found in /Users/davec/.hermes/profiles/cc/state.db
- Session title: "KanBan example and triage explanation"
- Model used: kilo-auto/free via billing_provider: kilocode
- Session metrics: 60 messages, 31 tool calls, 50262 input tokens, 8099 output tokens
- Schema includes extensive tracking for billing, compression, git metadata, and activity provenance

## Concepts
- sqlite schema inspection
- session management
- token usage tracking
- profile-based storage

## Files
- `/Users/davec/.hermes/profiles/cc/state.db`

_Importance: 5 · Confidence: 1_
