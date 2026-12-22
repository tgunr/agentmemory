---
type: CommandRun
title: Explored recipient disclosure logic in AppState.swift
description: grep for shownRecipients and func recipients in FreefallApp state
resource: agentmemory://observation/obs_mxxbksop_e68f482ced9a
tags: ["Swift computed properties", "consent/disclosure system", "recipient filtering", "AppState", "commandrun"]
timestamp: 2026-12-21T13:37:37.081071+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Ran a terminal grep to locate recipient-related code in app/Sources/FreefallApp/AppState.swift. The output revealed how shownRecipients is derived from recipients(includeLive:), how disclosure acceptance gates data sharing via consent coverage, and how the recipients function and decider spec are constructed, surfacing the app's disclosure/consent architecture.

## Facts
- Line 227: shownRecipients computed property calls recipients(includeLive: live || wantsLive)
- Line 230: disclosureAccepted checks consent.covers(shownRecipients)
- Line 582-588: func recipients(includeLive:) delegates to Disclosure.recipients with provider, model, liveProvider, openAIKey, localBaseURL, voiceLocal, decider, brainSpecs, baseURL
- Line 599-602: deciderSpec falls back to Disclosure.deciderSpec(env:configText:) when brain has not reported
- Command ran in /Users/davec/Work/freefall

## Concepts
- Swift computed properties
- consent/disclosure system
- recipient filtering
- AppState

## Files
- `app/Sources/FreefallApp/AppState.swift`

_Importance: 5 · Confidence: 1_
