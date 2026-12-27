---
type: Search
title: PopClip URL scheme and extension installation
description: web_search results for popclip:// URL scheme
resource: agentmemory://observation/obs_mxuef94o_f058333b269b
tags: ["PopClip URL scheme", "macOS URI handler", "PopClip extension installation", "popclip://", "search"]
timestamp: 2026-12-19T12:33:58.776146+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 3
confidence: 1
---
# Summary

A web search was performed to understand the popclip:// URL scheme and how to install PopClip extensions. Results confirm PopClip is a macOS utility that intercepts custom URI links and provides extensions via .popclipext files, with support for registering arbitrary URI schemes through macOS defaults.

## Facts
- PopClip is a Mac app that handles custom URI schemes (e.g., bluesky://) that web browsers cannot open natively
- Additional URI schemes are registered via: defaults write com.pilotmoon.popclip OtherURLSchemes -array scheme1 scheme2
- PopClip extensions are installed by double-clicking .popclipext files; they appear in PopClip's Extensions pane
- PopTranslate extension uses poptranslate://translate, /define, /explain, /rewrite URL schemes
- Find Any File supports fafapp://find URL scheme and offers a PopClip extension
- PopClip is available from the Apple App Store with over 100 extensions

## Concepts
- PopClip URL scheme
- macOS URI handler
- PopClip extension installation
- popclip://

## Files
- `https://support.watchmanmonitoring.com/hc/en-us/articles/218292843-Use-PopClip-to-open-URI-links`
- `https://poptranslate.app/manual/popclip-extension/`
- `https://findanyfile.app/url-scheme.php`

_Importance: 3 · Confidence: 1_
