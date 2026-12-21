---
type: WebFetch
title: PopClip JavaScript environment documentation retrieved
description: Fetched js-environment.md from popclip.app/dev via browser_exec
resource: agentmemory://observation/obs_mxubvoxl_e94cfb57dd10
tags: ["PopClip JavaScript API", "PopClip extensions", "popclip global object", "JavaScript sandbox", "webfetch"]
timestamp: 2026-12-19T11:22:46.905791+00:00
source: agentmemory
session_id: local-00ccf84c335c67ad55ce1895147573a4337d30fde9ac02ae31bcf2d13509d643
importance: 4
confidence: 1
---
# Summary

A browser_exec tool fetched the PopClip JavaScript environment documentation from popclip.app/dev/js-environment.md to understand the extension API. The output reveals the secure sandboxed JS environment, the global popclip object with input/context/modifiers/options properties, and available methods like pasteText, copyText, showText, openUrl, pressKey, pressKeys, and runAppleScript. TypeScript definitions are provided via popclip.d.ts for editor autocomplete.

## Facts
- PopClip JavaScript actions run in a secure sandbox that cannot access the filesystem
- The global popclip object provides readonly properties including popclip.input.text, matchedText, regexResult, html, markdown, data.urls, context.browserUrl/Title, context.appName/Identifier, modifiers, and options
- PopClip global methods include pasteText(), copyText(), showText(), openUrl(), pressKey(), pressKeys(), and runAppleScript()
- TypeScript definitions are available at https://www.popclip.app/dev/popclip.d.ts
- The output was truncated after approximately 18000 characters of the JS environment doc

## Concepts
- PopClip JavaScript API
- PopClip extensions
- popclip global object
- JavaScript sandbox

_Importance: 4 · Confidence: 1_
