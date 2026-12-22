---
type: CommandRun
title: Inspected BuddyModel.swift bubble timing and confirmation logic
description: Read-only grep of Freefall client UI model; status ok, 94 ms
resource: agentmemory://observation/obs_mxxgknl6_5e4bc87abcf2
tags: ["Swift", "bubble typewriter animation", "confirmation countdown", "injected input detection", "Equatable model", "commandrun"]
timestamp: 2026-12-21T15:57:28.554151+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

A read-only grep inspected the Swift model behind the buddy bubble and confirmation pill in the Freefall client. It captured type-on timing, expiry and fade rules for say bubbles, countdown remaining logic, and approval-settle/input-origin guards. The output was truncated, so later model members remain unknown.

## Facts
- The command grepped app/Sources/FreefallClient/UI/BuddyModel.swift for func say, struct Bubble, class Bubble, and visible(at with 30 lines of context and head -80.
- BuddyModel.swift defines an Equatable public struct Bubble with nested Style enum cases transcript and say, plus text, style, and start properties.
- For style .say, visible(at time:) returns min(text.count, max(0, Int((time - start) / per))) where per = min(0.022, 0.9 / Double(max(1, text.count))); transcript returns text.count.
- expired(at time:) returns false for transcript; for say it uses typed = min(0.9, 0.022 * Double(text.count)), counts space-separated words, and returns true when time > start + typed + 3 + 0.04 * words + Theme.Duration.slow.
- opacity(at time:) returns 1 for transcript; for say it computes typed and fadeStart = start + typed + 3 + 0.04 * words and returns 1 before fadeStart, then max(0, 1 - (time - fadeStart) / Theme.Duration.slow).
- Confirm struct has id, summary, total, start, pausedFor default 0, and optional hoverStart; remaining(at time:) subtracts pausedFor plus any hover duration from total and clamps at 0.
- say(_:) and transcript(_:) replace the current bubble with style .say or .transcript at Self.now.
- ConfirmSource enum cases click, key, accessibility with raw value accessibility action, and program; approveSettle is 0.5 seconds so early approvals do not count.
- BuddyModel has clock closure defaulting to BuddyModel.now, injectedReason closure defaulting to BuddyModel.liveInjectedReason(), and public onLog callback; liveInjectedReason returns 'the event was posted by Freefall' for events where InjectedInput.isOurs is true, or 'Freefall was posting input' while InjectedInput.shared.posting is true.
- The tool output was truncated after liveInjectedReason, so later BuddyModel members were not shown.

## Concepts
- Swift
- bubble typewriter animation
- confirmation countdown
- injected input detection
- Equatable model

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/UI/BuddyModel.swift`

_Importance: 3 · Confidence: 1_
