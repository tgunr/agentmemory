---
type: FileRead
title: Read KeyCheck.swift key verification logic
description: Inspected lines 110-220 of FreefallCore/KeyCheck.swift to understand API key validation
resource: agentmemory://observation/obs_mxw0vgje_06befecb4533
tags: ["Swift", "API key validation", "HTTP status code mapping", "URLSession", "Verdict enum", "custom base URL / cleartext", "fileread"]
timestamp: 2026-12-20T15:50:12.602927+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

Read KeyCheck.swift lines 110-220 to inspect how API key verification works. The verdict function converts HTTP status codes into a Verdict enum, with special handling so custom base URLs that fail to respond mark the key unverified rather than blocking setup.

## Facts
- The file defines `request(provider:key:) -> URLRequest?`, which returns the request when the plan is .send and nil otherwise.
- `verdict(status:custom:)` maps HTTP status to a Verdict: nil gives .notVerified for custom base URLs or .unreachable otherwise; 200..<300 gives .valid; 401/403 give .refused; 402/429 give .limited; 400 with !custom gives .refused (Gemini API_KEY_INVALID); the default gives .notVerified for custom or .unreachable otherwise.
- `check(provider:key:baseURL:allowCleartext:send:)` is async and returns a Verdict via plan: .none -> .unreachable, .saveUnchecked -> .notVerified, .send(request, custom) -> verdict(status: await send(request), custom: custom).
- The `send` closure is the network layer (URLSession in the app, a stub in tests); custom base URLs with no usable answer (gateway without a models list, server error, no connection) save the key as notVerified instead of blocking setup, while a refusal remains a refusal.

## Concepts
- Swift
- API key validation
- HTTP status code mapping
- URLSession
- Verdict enum
- custom base URL / cleartext

## Files
- `app/Sources/FreefallCore/KeyCheck.swift`

_Importance: 3 · Confidence: 1_
