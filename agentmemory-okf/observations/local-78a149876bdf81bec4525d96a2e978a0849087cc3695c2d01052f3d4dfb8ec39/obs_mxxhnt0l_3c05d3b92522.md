---
type: CommandRun
title: Explore FreefallCore sources for persistence and KeychainStore
description: Inspected /Users/davec/Work/freefall app/Sources/FreefallCore and grepped for save/write/KeychainStore definitions
resource: agentmemory://observation/obs_mxxhnt0l_3c05d3b92522
tags: ["Swift", "persistence", "UserDefaults", "KeychainStore", "FreefallCore", "commandrun"]
timestamp: 2026-12-21T16:27:55.173626+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

The agent listed the FreefallCore module and grepped for persistence entry points plus a KeychainStore. Save/write functions were found in four files, while no KeychainStore or read function exists in this module, clarifying where app state is persisted.

## Facts
- app/Sources/FreefallCore/ contains 40 Swift files including Companion.swift, Memory.swift, UpdateInstall.swift, InputReadiness.swift, Keys.swift, Protocol.swift
- Companion.swift:50 defines public func save(to d: UserDefaults)
- InputReadiness.swift:183 defines public static func write(_ status: Status, to url: URL = statusURL())
- Memory.swift:70 defines public func save() throws
- UpdateInstall.swift:340 defines func save(_ s: UpdateInstall.State) throws
- No KeychainStore type or func read definitions matched in FreefallCore

## Concepts
- Swift
- persistence
- UserDefaults
- KeychainStore
- FreefallCore

## Files
- `app/Sources/FreefallCore/Companion.swift`
- `app/Sources/FreefallCore/InputReadiness.swift`
- `app/Sources/FreefallCore/Memory.swift`
- `app/Sources/FreefallCore/UpdateInstall.swift`

_Importance: 3 · Confidence: 1_
