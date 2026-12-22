---
type: CommandRun
title: browser_exec: PopClip changelog version check
description: Fetched https://www.popclip.app/changelog and printed lines 110–200 to review version context of keychain/secret changes
resource: agentmemory://observation/obs_mxuc5m8d_9eced5c205e5
tags: ["browser automation", "changelog parsing", "PopClip version compatibility", "commandrun"]
timestamp: 2026-12-19T11:30:29.965855+00:00
source: agentmemory
session_id: local-00ccf84c335c67ad55ce1895147573a4337d30fde9ac02ae31bcf2d13509d643
importance: 4
confidence: 1
---
# Summary

A browser_exec command navigated to the PopClip changelog and extracted lines 110–200, revealing details about version 2026.7.x including paid update conditions, new features, reverted clipboard behavior, and developer-facing changes. This was done to check version context related to keychain/secret changes, likely for compatibility or migration planning.

## Facts
- Tool: browser_exec, tool_call_id: call_70fa025d51cd2b360740e089, task_id: 65faddde-c639-45ec-8816-c5a69be9b8b0
- Status: ok, duration_ms: 1257, no error
- PopClip versions 2026.7 and later are a paid update for users who bought on the App Store in 2018 or earlier
- New features include function-key-only shortcuts, View Source command with Export/Copy Snippet, per-action Extension submenu, Swedish localization
- Reverted clipboard behavior to "keep on clipboard" default after feedback from 2026.7
- Built-in actions (Cut, Copy, Paste, Search, Open Link, Reveal in Finder, Dictionary, Spelling) are now implemented as ordinary PopClip extension snippets
- JavaScript environment gained ability to run AppleScripts and Shortcuts from within JS code

## Concepts
- browser automation
- changelog parsing
- PopClip version compatibility

## Files
- `https://www.popclip.app/changelog`

_Importance: 4 · Confidence: 1_
