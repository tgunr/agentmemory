---
type: CommandRun
title: himalaya message read fails due to unsupported --preview flag
description: Terminal command attempted to read 4 email messages but all failed
resource: agentmemory://observation/obs_mxwmp8ck_f1ef56103b51
tags: ["himalaya email CLI", "command line argument error", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T02:01:13.604149+00:00
source: agentmemory
session_id: local-3af9fb6bd012f203d43707158429e5be0bdacc05a12c46fe3084557657d4cd3a
importance: 3
confidence: 1
---
# Summary

A shell loop attempted to read four email messages using the himalaya CLI email client with an unsupported --preview flag. Every invocation failed with "unexpected argument '--preview'", so no messages were actually read. The underlying shell command exited with code 0, so the tool wrapper reported success even though the email reads did not complete.

## Facts
- Command looped over message IDs 369820, 369815, 369812, 369793 using himalaya message read --account default --preview --no-headers
- All four invocations failed with: error: unexpected argument '--preview' found
- Correct himalaya usage is: himalaya message read --account <NAME> <ID> (no --preview flag supported)
- Shell exit code was 0 and tool status reported ok despite application-level errors

## Concepts
- himalaya email CLI
- command line argument error
- terminal command execution

_Importance: 3 · Confidence: 1_
