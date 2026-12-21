---
type: conversation
title: Freefall OpenAI key issue traced to old build launch
description: post_tool_use hook observation
resource: agentmemory://observation/obs_mxw2sw2o_6afad9fb2219
tags: ["LaunchServices app registration", "provider fallback", "Keychain API key storage", "macOS privacy permissions", "conversation"]
timestamp: 2026-12-20T16:44:12Z
source: agentmemory
session_id: hermes-cfeb6275cc6443610bda3ba0f8ed11d6b069b2328a1c5d9736715188f6c56468
importance: 5
confidence: 1
---
# Summary

The user was launching an old Freefall build still registered with LaunchServices instead of the current /Applications/Freefall.app. That old build's provider lookup fell back to OpenAI, triggering the key error. The old bundle was trashed, LaunchServices was cleaned up, and a clean launch confirmed the Kilo provider now works with the key sourced from the login Keychain. Remaining work is granting Screen Recording and Accessibility permissions to the new bundle.

## Facts
- User opened /Applications/Freefall but still got OpenAI key popover
- Old Dec-17 build was moved to app/build/Freefall-previous-installed.app but remained registered with macOS LaunchServices
- Old build's BrainLaunch.provider(named: "Kilo") fell back to providers[0] = OpenAI, causing the key notice
- Brain log showed bundled python from Freefall-previous-installed.app and model openrouter:kilo-auto/efficient needing OPENROUTER_API_KEY
- readiness.json confirmed app_path pointed to Freefall-previous-installed.app with model_key: missing
- Moved old bundle to ~/.Trash/Freefall-previous-installed.app, unregistered from LaunchServices, re-registered /Applications/Freefall.app
- Relaunched with scrubbed environment (no KILO_API_KEY, no PYTHONPATH)
- pgrep showed /Applications/Freefall.app/Contents/MacOS/Freefall (PID 13915), brain PID 13918 --app-provider kilo:kilo-auto/efficient
- brain.log shows model kilo:kilo-auto/efficient uses KILO_API_KEY from Freefall.app Keychain
- readiness.json now shows provider: "Kilo", model_key: "saved", problems: ["screen-recording","accessibility"]
- Two remaining user actions: enable Screen Recording and Accessibility permissions for Freefall in System Settings, then quit and reopen

## Concepts
- LaunchServices app registration
- provider fallback
- Keychain API key storage
- macOS privacy permissions

## Files
- `/Applications/Freefall.app`
- `~/Library/Logs/Freefall/brain.log`
- `~/Library/Logs/Freefall/brain.2.log`
- `readiness.json`

_Importance: 5 · Confidence: 1_
