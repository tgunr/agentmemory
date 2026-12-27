---
type: file_edit
title: Refactor smoke-test module loading to use entryRequire instead of global Module._load patch
description: tools/smoke-test.js in kanban workspace t_910c8483
resource: agentmemory://observation/obs_mxudskro_e5988658ad0e
tags: ["module loading interception", "relative require resolution", "PopClip extension bundle", "smoke testing", "file_edit"]
timestamp: 2026-12-19T12:16:20.772044+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

The smoke test previously monkey-patched Module._load globally to swap in a fake axios transport, which could leak across runs and broke relative requires. The edit introduces an entryRequire closure that keeps the axios substitution scoped to the wrapped action and resolves relative requires from the extension bundle root (BUNDLE/hermes.js), matching PopClip's resolution behavior. The global patch and its finally restoration were removed.

## Facts
- File edited: /home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js
- Replaced global Module._load monkey-patch with a custom entryRequire function
- entryRequire intercepts "axios" specifier to return transport, and resolves relative (dot-prefixed) specifiers via Module.createRequire from BUNDLE/hermes.js
- Non-relative specifiers fall through to the standard require()
- Removed the finally block that restored original Module._load, since it is no longer patched
- Wrapped action now receives entryRequire instead of the default require
- Original unused `originalLoad` variable declaration remains

## Concepts
- module loading interception
- relative require resolution
- PopClip extension bundle
- smoke testing

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`

_Importance: 5 · Confidence: 1_
