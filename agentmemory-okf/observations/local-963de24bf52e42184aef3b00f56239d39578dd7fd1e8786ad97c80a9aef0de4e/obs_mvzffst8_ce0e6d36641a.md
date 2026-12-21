---
type: Search
title: Search deep-link routing and "chat" references in Hermes desktop app
description: grep across desktop electron, src, and website docs for deep link handling
resource: agentmemory://observation/obs_mvzffst8_ce0e6d36641a
tags: ["deep link protocol handling", "Electron desktop app architecture", "hermes:// URL scheme routing", "reserved deep link kinds", "session resume behavior", "deep link protocol", "search"]
timestamp: 2026-11-02T15:41:50.105083+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 4
confidence: 1
---
# Summary

Ran three greps to locate deep-link handling and chat-related routing in the Hermes desktop app. Deep link logic lives in apps/desktop/electron/deep-link-protocol.ts with reserved kinds defined in apps/desktop/src/lib/hermes-open-target.ts; the desktop docs note deep links are never overridden by the resume-last-session setting, but no 'chat' deep-link target was found in electron deep-link files or docs.

## Facts
- Deep link files in apps/desktop/electron: deep-link-protocol.ts and deep-link-protocol.test.ts
- grep for 'chat' in apps/desktop/electron/deep-link*.ts returned no matches
- apps/desktop/src/lib/hermes-open-target.ts:20 defines RESERVED_DEEP_LINK_KINDS as a Set (constant name; literal set contents not shown)
- website/docs/reference/cli-commands.md:132 lists --provider values including auto, openrouter, nous, openai-codex, anthropic, gemini, deepseek, bedrock, and many others
- website/docs/user-guide/desktop.md:401 documents "Reopen Last Chat on Launch" — cold start resumes last session by default, toggled via Settings → Appearance or display.resume_last_session: false in config.yaml; deep links and explicit destinations are never overridden
- No documentation matches for 'chat' combined with hermes:// or deep link

## Concepts
- deep link protocol handling
- Electron desktop app architecture
- hermes:// URL scheme routing
- reserved deep link kinds
- session resume behavior
- deep link protocol

## Files
- `apps/desktop/electron/deep-link-protocol.ts`
- `apps/desktop/electron/deep-link-protocol.test.ts`
- `apps/desktop/src/lib/hermes-open-target.ts`
- `website/docs/user-guide/desktop.md`
- `website/docs/reference/cli-commands.md`

_Importance: 4 · Confidence: 1_
