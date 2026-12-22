---
type: CommandRun
title: Read AppState.swift demo and recovery code sections
description: Terminal sed command extracted lines 1125-1180 and 1400-1440 of FreefallApp state module
resource: agentmemory://observation/obs_mxxbgjxi_97ff852c48e4
tags: ["Swift", "iOS/macOS app development", "State machine", "Demo mode / first look", "Connection recovery / reconnection policy", "Brain/session management", "commandrun"]
timestamp: 2026-12-21T13:34:19.110689+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command extracted two sections of AppState.swift from the FreefallApp project. The code reveals a Swift state module managing a first-look/demo mode, brain/session lifecycle, connection recovery with retry policy, and companion notice display. This matters for understanding how the app orchestrates demo flows and reconnection behavior before user consent.

## Facts
- Command read app/Sources/FreefallApp/AppState.swift lines 1125-1180 and 1400-1440 via sed
- runFirstLook() starts a dry-run demo using Self.instantDemoText and calls connect()
- endFirstLook() closes the session, sets status to .off, and stops the brain if disclosure is not accepted
- demoProgress(_: TaskUpdated) handles task completion for firstLook and demo states, then calls connect()
- stop() drops pending text, calls session?.userStop(), and cancels first look
- recover(after:) implements policy-based reconnection attempts gated on disclosureAccepted
- notify(_:state:) updates overlay model state and text from CompanionNotice

## Concepts
- Swift
- iOS/macOS app development
- State machine
- Demo mode / first look
- Connection recovery / reconnection policy
- Brain/session management

## Files
- `app/Sources/FreefallApp/AppState.swift`

_Importance: 4 · Confidence: 1_
