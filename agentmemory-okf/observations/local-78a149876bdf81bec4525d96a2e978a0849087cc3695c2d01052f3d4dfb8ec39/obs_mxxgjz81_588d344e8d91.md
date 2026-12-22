---
type: CommandRun
title: Inspected ai.freefall.app defaults and test domains
description: Terminal command read macOS defaults for the Freefall app configuration
resource: agentmemory://observation/obs_mxxgjz81_588d344e8d91
tags: ["macOS defaults", "preference plist", "app test domains", "local WebSocket endpoint", "provider/model configuration", "commandrun"]
timestamp: 2026-12-21T15:56:56.977333+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

A terminal command inspected macOS defaults for the ai.freefall.app bundle and its registered domains. It returned live app preferences such as a local WebSocket brain endpoint, drive mode, Kilo provider/model, voice settings, and many app/test domains. This helps diagnose configuration and test-environment setup without modifying anything.

## Facts
- The terminal command exited with code 0 and no error.
- defaults read ai.freefall.app returned preferences including brainURL = ws://127.0.0.1:8765/v1/session.
- Configuration includes mode = drive, captureMode = screen, followCursor = 0, driveConsent = 1, onboarded = 1, provider = Kilo, model = kilo-auto/efficient, and providerPickedForMe = 0.
- disclosureRecipients = (Google, Kilo Code, OpenAI, OpenRouter).
- The companion field is present with length 110 and starts with encoded JSON beginning {"open": in the truncated output.
- Voice settings include voiceOn = 1, voiceEngine = system, voiceLanguage = en, voiceLocal = 0, voiceName = com.apple.voice.compact.en-US.Samantha, voiceRate = 0.5499621975806451, speed = 0.5, and empty speechModel.
- updateDailyCheck = 1, updateLastCheck = 2026-12-21 15:44:16 +0000, showBuddy = 1, and speed = 0.5.
- defaults domains includes ai.freefall.app plus 21 ai.freefall.app.* test domains covering first-model, injected-store, input-readiness, listening-watch, live-voice-default, onboarding, report, selftest, update-default/update-gate/update-menu, voice-default, and popover-layout tests.
- defaults domains also includes eight UUID-based freefall.tests.* domains: 358C03ED-0744-473D-A1C2-DD15FD7CA0D8, 4AFAEB20-6547-4D74-AC91-5D53B0FB0693, 803991D6-2183-4D65-BDD1-508CC770D3F7, 91299356-C53C-4267-A5FE-E44AE3804C61, C82CA5D6-F2D1-4ED9-BB5E-A033217BA699, C871FC3C-E7AC-4951-B5DF-E715675B2A28, D540B9A3-A62D-465F-9236-60A608E033D4, and F540E357-2C52-4B41-BB7F-7E92374F4694.

## Concepts
- macOS defaults
- preference plist
- app test domains
- local WebSocket endpoint
- provider/model configuration

_Importance: 3 · Confidence: 1_
