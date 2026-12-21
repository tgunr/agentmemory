---
type: CommandRun
title: BetterTouchTool binary AI API key symbols extracted
description: strings + grep on BetterTouchTool MacOS binary for BTTAIAPIKey and keychain-related symbols
resource: agentmemory://observation/obs_mwcmo0nu_b6c77f71026d
tags: ["macOS binary analysis", "strings command", "Swift mangled symbols", "API key management", "commandrun"]
timestamp: 2026-11-11T21:25:11.125850+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

Ran strings and grep against the BetterTouchTool binary to surface AI API key management internals. The binary contains dedicated views, prompts, and credentials for importing AI API keys, including missing-key prompting and direct-load logic, suggesting built-in LLM provider key storage functionality. These symbols provide a map for understanding or interacting with BTT's AI configuration layer.

## Facts
- Binary path: /Applications/Setapp/BetterTouchTool.app/Contents/MacOS/BetterTouchTool
- Found AI API key UI symbols: BTTAIAPIKeyEntryView, BTTAIImportAPIKeyPrompt, BTTAIImportAPIKeyInput, BTTAIImportCredential
- Found logic symbols: _promptForMissingAIAPIKeys, promptForMissingAIAPIKeys, didLoadDirectAPIKey, BTTAIAPIKeyResolved
- Found Swift class mangled names: _TtC15BetterTouchTool23BTTAIImportAPIKeyPrompt, _TtC15BetterTouchToolP33_B3AA5BB507651D3042790547A44FB5F322BTTAIImportAPIKeyInput
- Found literal keys BTTAIAPIKey through BTTAIAPIKey15
- Found Objective-C style literals BTTAIAPIH, BTTAIModH, BTTAICusH, BTTAIAPII, BTTAIModI, BTTAICusI
- No direct matches for kSecAttrService, kSecClassGeneric, SecItemAdd, SecItemCopyMatching in this grep output
- Command exit code: 0, no errors

## Concepts
- macOS binary analysis
- strings command
- Swift mangled symbols
- API key management

## Files
- `/Applications/Setapp/BetterTouchTool.app/Contents/MacOS/BetterTouchTool`

_Importance: 5 · Confidence: 1_
