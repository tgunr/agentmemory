---
type: discovery
title: PopClip changelog reveals secret option type and AuthResult support
description: browser_exec scrape of https://www.popclip.app/dev/changelog
resource: agentmemory://observation/obs_mxuc8aj4_75f5feeec44f
tags: ["PopClip extension development", "macOS Keychain storage", "option type secret", "AuthResult object", "popclip.signInRequiredError", "popclip.settingsRequiredError", "discovery"]
timestamp: 2026-12-19T11:32:34.768925+00:00
source: agentmemory
session_id: local-00ccf84c335c67ad55ce1895147573a4337d30fde9ac02ae31bcf2d13509d643
importance: 5
confidence: 1
---
# Summary

A browser automation script scraped the PopClip developer changelog to verify secret option support. The findings confirm PopClip now supports a dedicated secret option type backed by macOS Keychain, an expanded AuthResult object with label and expiry, and new error methods for auth/settings flows—relevant for extension development involving sensitive credentials.

## Facts
- Option type "secret" added for storing strings in macOS Keychain instead of PopClip preferences file (useful for passwords/API keys)
- Auth function can now return AuthResult object { secret, label, expiresIn } instead of bare secret string; label shown as signed-in account identifier
- New methods popclip.signInRequiredError() and popclip.settingsRequiredError() return errors routing users to extension settings UI
- Unsigned extensions now only purge secret-type options when replacing a signed extension with same identifier
- Task ID: 1ba9cc93-a6c4-4712-a320-fc05777e58b7; tool_call_id: call_25b1d9d4fba6bd3936deabc4

## Concepts
- PopClip extension development
- macOS Keychain storage
- option type secret
- AuthResult object
- popclip.signInRequiredError
- popclip.settingsRequiredError

## Files
- `/home/davec/.hermes/cache/browser-use/workspace/1ba9cc93-a6c4-4712-a320-fc05777e58b7`

_Importance: 5 · Confidence: 1_
