---
type: conversation
title: Committed mode-change reconnect fix on local branch 9d90ebe
description: FreefallApp now calls connect() on every mode change after disclosure acceptance
resource: agentmemory://observation/obs_mxxbq2fs_79803a52b500
tags: ["mode change reconnect", "AppState didSet connect()", "LiveReconnectFailureTests", "conversation"]
timestamp: 2026-12-21T13:41:43Z
source: agentmemory
session_id: hermes-cfeb6275cc6443610bda3ba0f8ed11d6b069b2328a1c5d9736715188f6c56468
importance: 5
confidence: 1
---
# Summary

A commit was made on the local branch fixing a bug where switching modes (Background/Guide/Drive) left the header stuck on "Not connected" until the next request. The fix makes AppState's mode didSet call connect() on every mode change once disclosure is accepted, and adds a regression test. Tests pass, working tree is clean, but the built app in /Applications is still stale because make app was interrupted earlier.

## Facts
- Commit 9d90ebe on branch `local`: "A mode change reopens the session without Live; the popover no longer sits on 'Not connected'", 2 files changed, 26 insertions, 3 deletions
- app/Sources/FreefallApp/AppState.swift — mode's didSet now calls connect() on every mode change once disclosure is accepted; previously only connected when Live was on
- app/Tests/FreefallAppTests/LiveReconnectFailureTests.swift — added test aModeChangeReopensTheSessionWithoutLive
- Swift tests passed: 103 tests, 4 suites, exit 0; earlier FreefallClient failures were Hermes' PYTHONPATH breaking PIL, not code issues
- Working tree clean; nothing pushed (local has no upstream)
- Previous make app interrupted (Terminated: 15); /Applications/Freefall.app is old binary sha a1b2c409… and lacks the fix; reconnect seen now is from app restart
- Offer made to run make app, copy bundle to /Applications, and relaunch Freefall (~1 min)

## Concepts
- mode change reconnect
- AppState didSet connect()
- LiveReconnectFailureTests

## Files
- `app/Sources/FreefallApp/AppState.swift`
- `app/Tests/FreefallAppTests/LiveReconnectFailureTests.swift`

_Importance: 5 · Confidence: 1_
