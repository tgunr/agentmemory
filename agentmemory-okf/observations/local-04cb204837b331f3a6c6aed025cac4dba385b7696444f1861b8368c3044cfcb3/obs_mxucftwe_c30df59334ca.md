---
type: CommandRun
title: Fetch PopClip TypeScript definitions for pasteboard/status APIs
description: Downloaded popclip.d.ts (120,729 bytes) from popclip.app/dev to inspect the PopClip runtime API
resource: agentmemory://observation/obs_mxucftwe_c30df59334ca
tags: ["PopClip extension API", "TypeScript declarations", "pasteboard/clipboard API", "macOS", "auth error handling", "commandrun"]
timestamp: 2026-12-19T11:38:26.462430+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

The agent fetched PopClip's official TypeScript declaration file to confirm the exact runtime API surface for extension development, focusing on pasteboard operations, status messaging, and auth/settings error constructors. This reference will guide implementation of a PopClip extension that reads and writes clipboard content.

## Facts
- Downloaded popclip.d.ts (120,729 bytes) to /tmp/popclip.d.ts with curl from https://www.popclip.app/dev/popclip.d.ts using max-time 20
- Typings expose runtime globals `popclip`, `util`, and `pasteboard`; PopClipContext has a `context: Context` property
- Pasteboard API includes `pasteText(text: string, options?: PasteOptions): Promise<void>` and `copyText(text: string, options?: CopyOptions): Promise<void>`; both resolve once content is committed and may show a "Copied" notification
- PasteOptions supports a transformation of pasteboard content, default `none`
- Status/UI methods include `showText(text: string, ...)`, `showSuccess(): void`, and `showFailure(): void`
- Error helpers include `signInRequiredError(message?: string)` and `settingsRequiredError(message?: string)`, typically thrown after detecting `isAuthError(e)`
- `pasteboard` implements a `Pasteboard` interface with a plain-text `text` property backed by UTI `public.utf8-plain-text`, plus `PasteboardContent` indexed by UTI for raw content; setting `pasteboard.text` does not show the "Copied" notification

## Concepts
- PopClip extension API
- TypeScript declarations
- pasteboard/clipboard API
- macOS
- auth error handling

## Files
- `/tmp/popclip.d.ts`

_Importance: 5 · Confidence: 1_
