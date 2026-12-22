---
type: CommandRun
title: Inspect everyKeyAccount keylist for Freefall brain launch
description: Grep of BrainLaunch.swift plus call site in AppState.swift while investigating key handling
resource: agentmemory://observation/obs_mxxhopyi_6e42a5b98abf
tags: ["Swift", "Keychain accounts", "brain process launch", "provider model spec", "AppState lifecycle", "commandrun"]
timestamp: 2026-12-21T16:28:37.866865+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 2
confidence: 1
---
# Summary

The agent traced how Freefall enumerates Keychain accounts to pass credentials to the brain process, locating the everyKeyAccount helper and its use inside AppState's ensureBrain. This matters because the key list must cover all providers and any stored accounts so a brain can start and logs can be scrubbed correctly.

## Facts
- everyKeyAccount(stored:) is a public static func in app/Sources/FreefallCore/BrainLaunch.swift around line 269, returning the list of every Keychain account a key may be saved under so reports can scrub older brain logs from any provider.
- It builds the list from providers.compactMap(\.keyAccount) plus literal "GEMINI_API_KEY" and "OPENAI_API_KEY", then appends entries from the stored parameter, skipping empty strings and duplicates.
- The call site in app/Sources/FreefallApp/AppState.swift around lines 805-830 shows a lazy ensureBrain closure that reads brainAccounts via brainKeys and passes keys: { read(accounts) } to brain.ensure(brainURL:providerSpec:arguments:keys:done:).
- Nearby code handles a failed brain start by calling failPending, endLiveWithoutSession, and recover(after:) on reconnect; endLiveWithoutSession turns Live off and shows the error "No brain to talk to: Live is off".

## Concepts
- Swift
- Keychain accounts
- brain process launch
- provider model spec
- AppState lifecycle

## Files
- `app/Sources/FreefallCore/BrainLaunch.swift`
- `app/Sources/FreefallApp/AppState.swift`

_Importance: 2 · Confidence: 1_
