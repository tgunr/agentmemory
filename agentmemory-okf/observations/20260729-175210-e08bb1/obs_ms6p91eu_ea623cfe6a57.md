---
type: CommandRun
title: Patched ComposerModelSource type to allow empty string
description: Terminal Python replacement in the desktop app session store
resource: agentmemory://observation/obs_ms6p91eu_ea623cfe6a57
tags: ["TypeScript union type", "ComposerModelSource", "session store", "empty string sentinel", "desktop app", "commandrun"]
timestamp: 2026-07-29T23:12:04.705599+00:00
source: agentmemory
session_id: 20260729_175210_e08bb1
importance: 4
confidence: 1
---
# Summary

A terminal Python script modified the desktop app's session store TypeScript type ComposerModelSource by inserting an empty string into the union. The replacement succeeded and printed fixed. This likely allows a blank or unset model source value in the app.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop using python3.
- It replaced the ComposerModelSource union line in src/store/session.ts to include an empty string literal alongside 'default' and 'manual'.
- The script printed fixed and exited with code 0 and no error.

## Concepts
- TypeScript union type
- ComposerModelSource
- session store
- empty string sentinel
- desktop app

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 4 · Confidence: 1_
