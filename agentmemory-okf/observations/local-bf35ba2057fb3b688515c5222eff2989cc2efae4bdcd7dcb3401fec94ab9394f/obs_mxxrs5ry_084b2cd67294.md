---
type: Search
title: Searched Freefall codebase for Accessibility and AX references
description: grep across Swift, Obj-C, plist, and markdown files in ~/Work/freefall
resource: agentmemory://observation/obs_mxxrs5ry_084b2cd67294
tags: ["Accessibility", "AXIsProcessTrusted", "NSAccessibilityUsageDescription", "AT-SPI", "IUIAutomation", "secure field masking", "search"]
timestamp: 2026-12-21T21:11:14.494150+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 4
confidence: 1
---
# Summary

The agent ran a grep search across the Freefall codebase to locate all Accessibility/AX-related code and documentation. Results span documentation files, the macOS Info.plist usage description, and multiple Swift test files covering ControlPermission, SecureFieldMask, and WebFocus behavior. This maps where Accessibility permissions and AX APIs are used throughout the project.

## Facts
- Command completed in 836ms with status ok and no errors
- Found Accessibility references in clients/MONOREPO.md, clients/README.md, and clients/windows/README.md
- app/Resources/Freefall-Info.plist contains NSAccessibilityUsageDescription key explaining Freefall uses Accessibility to press buttons and type
- ControlPermissionTests.swift tests Accessibility naming behavior across macOS versions
- SecureFieldMaskTests.swift covers accessibility gating, held frames, and needsAccessibility error case
- SecureFieldMaskLiveTests.swift uses FREEFALL_LIVE_AX=1 env var and AXIsProcessTrusted() for real AX path tests
- SecureFieldWebFocusTests.swift references AXManualAccessibility for Chromium browser handling

## Concepts
- Accessibility
- AXIsProcessTrusted
- NSAccessibilityUsageDescription
- AT-SPI
- IUIAutomation
- secure field masking

## Files
- `clients/MONOREPO.md`
- `clients/README.md`
- `clients/windows/README.md`
- `app/Resources/Freefall-Info.plist`
- `app/Tests/FreefallCoreTests/ControlPermissionTests.swift`
- `app/Tests/FreefallClientTests/SecureFieldMaskTests.swift`
- `app/Tests/FreefallClientTests/SecureFieldMaskLiveTests.swift`
- `app/Tests/FreefallClientTests/SecureFieldWebFocusTests.swift`

_Importance: 4 · Confidence: 1_
