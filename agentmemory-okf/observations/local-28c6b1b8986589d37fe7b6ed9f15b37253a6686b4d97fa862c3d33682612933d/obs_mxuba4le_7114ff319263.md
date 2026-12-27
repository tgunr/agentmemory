---
type: WebFetch
title: PopClip JS environment docs: network access and TypeScript support
description: Fetched https://www.popclip.app/dev/js-environment network/TS sections
resource: agentmemory://observation/obs_mxuba4le_7114ff319263
tags: ["PopClip extension network entitlement", "XMLHttpRequest XHR", "axios", "macOS App Transport Security ATS", "TypeScript transpilation", "@popclip/types", "webfetch"]
timestamp: 2026-12-19T11:06:00.770732+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

Browser navigation extracted the network-access and TypeScript sections of PopClip's JavaScript environment documentation. It confirms that network access requires the "network" entitlement, uses PopClip's own XHR (with bundled axios), and is constrained by macOS ATS to https for named hosts. It also documents built-in TypeScript transpilation and the @popclip/types package for editor support.

## Facts
- XHR requires the "network" entitlement in the extension's entitlements array in config.
- PopClip provides its own XMLHttpRequest implementation; it is the only way for JavaScript code to access the network.
- PopClip bundles axios as a wrapper around XHR.
- macOS App Transport Security requires https for named hosts; http works only for localhost and numeric IP addresses.
- Example "Download Text" extension uses axios.get on popclip.input.data.urls[0] with entitlements: [network] and after: copy-result.
- PopClip has built-in TypeScript support: .ts files are transpiled to JS at load time with no type validation.
- Recommended tsconfig.json available in PopClip-Extensions repo; @popclip/types NPM package provides type definitions.
- Dev doc links include /dev/js-actions, /dev/js-modules, /dev/external-scripts, /dev/api/, /dev/config, /dev/auth, etc.

## Concepts
- PopClip extension network entitlement
- XMLHttpRequest XHR
- axios
- macOS App Transport Security ATS
- TypeScript transpilation
- @popclip/types

## Files
- `https://www.popclip.app/dev/js-environment`

_Importance: 5 · Confidence: 1_
