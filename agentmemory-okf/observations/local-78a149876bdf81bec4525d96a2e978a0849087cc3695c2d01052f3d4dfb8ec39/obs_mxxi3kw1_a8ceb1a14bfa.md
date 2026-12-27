---
type: FileRead
title: Read bundle.sh signing and build script
description: /Users/davec/Work/freefall/app/scripts/bundle.sh
resource: agentmemory://observation/obs_mxxi3kw1_a8ceb1a14bfa
tags: ["code signing", "macOS keychain", "adhoc/stable signing", "Swift package build", "shell script", "fileread"]
timestamp: 2026-12-21T16:40:11.137718+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

Read a section of the Freefall bundle.sh shell script that handles macOS code signing identity selection (adhoc vs stable, local keychain vs Apple Development identity) and then builds three Swift products before assembling .app bundles with entitlements and icons.

## Facts
- Script path: /Users/davec/Work/freefall/app/scripts/bundle.sh
- Observed lines 44-110+, covering sign_choice(), sign(), and make_app() functions
- SIGNING defaults to ${FREEFALL_SIGNING:-adhoc}; forced to stable when FREEFALL_LOCAL_SIGN=1
- LOCAL_KC is $HOME/Library/Keychains/freefall-signing.keychain-db
- sign_choice() prefers existing local signing identity, otherwise selects the single Apple Development identity or falls back to local via scripts/local-identity.sh
- Swift build targets three products: FreefallApp, FixtureApp, freefall-client
- make_app() builds .app bundles in $OUT with plist, entitlements, and optional icon

## Concepts
- code signing
- macOS keychain
- adhoc/stable signing
- Swift package build
- shell script

## Files
- `/Users/davec/Work/freefall/app/scripts/bundle.sh`

_Importance: 4 · Confidence: 1_
