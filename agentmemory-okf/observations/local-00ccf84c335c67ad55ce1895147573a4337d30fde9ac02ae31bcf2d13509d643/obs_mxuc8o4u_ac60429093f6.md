---
type: discovery
title: PopClip secret option type added in version 2024.3
description: Changelog search identified which PopClip release introduced secret options
resource: agentmemory://observation/obs_mxuc8o4u_ac60429093f6
tags: ["PopClip changelog", "secret option type", "macOS Keychain", "PopClip 2024.3", "バージョン履歴", "discovery"]
timestamp: 2026-12-19T11:32:52.398188+00:00
source: agentmemory
session_id: local-00ccf84c335c67ad55ce1895147573a4337d30fde9ac02ae31bcf2d13509d643
importance: 5
confidence: 1
---
# Summary

A browser_exec tool call searched PopClip's changelog to locate which version introduced secret options. The output revealed that PopClip 2024.3 (build 4508) added the secret option type, which stores strings in the macOS Keychain rather than in the PopClip preferences file, making it suitable for extensions handling sensitive data.

## Facts
- PopClip 2024.3 (build 4508) added "option type secret" for storing strings in macOS Keychain instead of PopClip preferences file
- Secret option type is useful for extensions that save sensitive information
- Discovery made by executing JavaScript on changelog page, examining lines 280-320
- Line 303 contains the secret option announcement under the 2024.3 release section

## Concepts
- PopClip changelog
- secret option type
- macOS Keychain
- PopClip 2024.3
- バージョン履歴

## Files
- `browser_exec (changelog webpage)`

_Importance: 5 · Confidence: 1_
