---
type: FileRead
title: Test suite for versioned prompts and model-client transports
description: Python unittest file covering prompt loading, JSON extraction, and stub model clients
resource: agentmemory://observation/obs_mxw2gg1v_3aefcfae718c
tags: ["unit testing", "prompt versioning", "model client stubs", "JSON extraction", "fileread"]
timestamp: 2026-12-20T16:34:31.363858+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 3
confidence: 1
---
# Summary

The observation shows the contents of a Python unit test file that validates prompt versioning, placeholder rendering, error handling for missing or incomplete prompt versions, custom prompt root discovery, JSON extraction from various formats, and stub model client behavior including substring matching and conservative defaults.

## Facts
- Test file imports from opportunity_scanner.model_client and opportunity_scanner.prompts
- PromptTests validates v1 loading, default version availability, placeholder rendering, missing/incomplete version errors, and custom root version discovery
- ExtractJsonTests validates _extract_json with plain JSON, markdown-fenced JSON, JSON with surrounding prose, empty input, and garbage input
- StubClientTests validates StubModelClient substring matching, conservative default responses, and complete_json parsing

## Concepts
- unit testing
- prompt versioning
- model client stubs
- JSON extraction

_Importance: 3 · Confidence: 1_
