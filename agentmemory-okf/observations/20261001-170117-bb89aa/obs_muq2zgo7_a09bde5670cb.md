---
type: CommandRun
title: Check macOS support on App Store pages for NFC apps
description: browser_exec script inspecting four App Store listings
resource: agentmemory://observation/obs_muq2zgo7_a09bde5670cb
tags: ["App Store scraping", "macOS compatibility check", "browser automation", "platform chips", "commandrun"]
timestamp: 2026-10-01T22:03:34.562416+00:00
source: agentmemory
session_id: 20261001_170117_bb89aa
importance: 3
confidence: 1
---
# Summary

A script was run via browser automation to determine whether four iOS apps support macOS by scraping their App Store pages. Results were mostly inconclusive: titles failed to load (showing "🐴"), compatibility info was "n/a" for three apps, and platform chips returned generic navigation links instead of per-app platform confirmation. Only NFC.cool yielded usable compatibility text showing an iOS 17.0+ requirement with no explicit macOS mention.

## Facts
- Checked 4 App Store URLs: NFC Tools (id1252827682), NFC.cool (id1249686798), NFC Tag Manager (id6446508354), Sortly (id482107544)
- Script extracted page title, compatibility text block, and platform chips (mac/iphone/ipad hrefs) via browser automation
- NFC.cool returned compatibility: "Requires iOS 17.0 or later", languages English + 34 more, age 4+, in-app purchases yes
- Other three apps returned title "🐴" and compatibility "n/a"
- Platform chips returned generic App Store links (/iphone/today, /ipad/today, /mac/discover) rather than app-specific platform badges
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/20261001_170117_bb89aa

## Concepts
- App Store scraping
- macOS compatibility check
- browser automation
- platform chips

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20261001_170117_bb89aa`

_Importance: 3 · Confidence: 1_
