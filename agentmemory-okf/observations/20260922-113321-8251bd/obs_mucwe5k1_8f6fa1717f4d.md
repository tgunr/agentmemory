---
type: CommandRun
title: Extracted codesign entitlements from MakerLook Preview app extension
description: Terminal command: codesign -dvv --entitlements on MakerLookPreview.appex
resource: agentmemory://observation/obs_mucwe5k1_8f6fa1717f4d
tags: ["codesign entitlements", "macOS app sandbox", "app extension", "commandrun"]
timestamp: 2026-09-22T16:38:02.398884+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 5
confidence: 1
---
# Summary

The post_tool_call hook captured a terminal command that read the code signing entitlements of the MakerLook Preview app extension. The plist output confirms it is a sandboxed macOS app extension signed by team 2NF7226F45, with read-only access to user-selected files and a shared keychain access group.

## Facts
- Command ran successfully with exit code 0 against /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex
- com.apple.application-identifier: 2NF7226F45.com.atomicgeese.makerlook.Preview
- com.apple.developer.team-identifier: 2NF7226F45
- com.apple.security.app-sandbox: true
- com.apple.security.files.user-selected.read-only: true
- keychain-access-groups contains: 2NF7226F45.com.atomicgeese.makerlook

## Concepts
- codesign entitlements
- macOS app sandbox
- app extension

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`

_Importance: 5 · Confidence: 1_
