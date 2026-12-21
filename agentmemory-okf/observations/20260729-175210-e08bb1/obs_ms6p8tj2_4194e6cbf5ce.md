---
type: Error
title: Patch failed on session.ts: wrong parameter names
description: Attempt to edit ComposerModelSource type and a preceding comment in desktop session store
resource: agentmemory://observation/obs_ms6p8tj2_4194e6cbf5ce
tags: ["TypeScript union type", "ComposerModelSource", "patch tool parameter naming", "session store", "state persistence for relaunch", "error"]
timestamp: 2026-07-29T23:11:54.488747+00:00
source: agentmemory
session_id: 20260729_175210_e08bb1
importance: 2
confidence: 1
---
# Summary

A patch attempt to adjust the ComposerModelSource union type in the desktop session store failed because the patch tool expects old_string/new_string keys, but the call supplied old_str/new_str. No file modification occurred; the edit must be retried with correct parameter names.

## Facts
- Tool: patch with mode "replace"; call returned error "old_string and new_string required"
- Patch targeted /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.ts
- Intended change: add '' to the ComposerModelSource union, changing it from 'default' | 'manual' to 'default' | 'manual' | ''
- Intended change also modified the trailing comment on the line: "// The last chat the user had open, so a relaunch lands back on it instead of an"
- Root cause: parameters were named new_str/old_str instead of new_string/old_string, so the tool found no match and aborted

## Concepts
- TypeScript union type
- ComposerModelSource
- patch tool parameter naming
- session store
- state persistence for relaunch

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 2 · Confidence: 1_
