---
type: Search
title: AppleScript queries macOS Notes for ABACUS API key
description: osascript read note named ABACUS_API_KEY containing secret value
resource: agentmemory://observation/obs_mthgzq98_d7afa33e0612
tags: ["AppleScript", "macOS Notes app", "API key", "credential exposure", "secrets management", "search"]
timestamp: 2026-08-31T16:46:03.687206+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 7
confidence: 1
---
# Summary

A terminal command ran an AppleScript that searched the macOS Notes app for notes containing "ABACUS". It returned a note named "ABACUS_API_KEY" whose plaintext includes an API key credential. This represents potential secret exposure through unstructured notes storage.

## Facts
- AppleScript executed via osascript targeted the macOS Notes application
- Query searched every note whose name contains "ABACUS"
- Found note titled "ABACUS_API_KEY" with plaintext content including a secret key value
- Actual API key value was redacted from this observation per secret handling rules
- Command exited with code 0 and no error

## Concepts
- AppleScript
- macOS Notes app
- API key
- credential exposure
- secrets management

_Importance: 7 · Confidence: 1_
