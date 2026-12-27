---
type: CommandRun
title: Himalaya message read failed on unsupported --preview
description: Attempted to preview email IDs 370125 and 370126 via himalaya CLI
resource: agentmemory://observation/obs_my1f7okq_5f0e241b3885
tags: ["Himalaya CLI", "email message reading", "CLI argument parsing", "unsupported option", "commandrun"]
timestamp: 2026-12-24T10:30:28.394171+00:00
source: agentmemory
session_id: local-693508d7b92c95c874e956fb1a053e9fe1a907a902fe33277fc49a76f523e3a3
importance: 2
confidence: 1
---
# Summary

A terminal call attempted to read two Himalaya emails using an unsupported --preview option. Both commands returned usage errors, so no previews were obtained.

## Facts
- Terminal command invoked himalaya message read for account default with message IDs 370125 and 370126.
- Both invocations failed because himalaya reported unexpected argument --preview found.
- The error suggested using -- --preview to pass the flag as a value and gave usage: himalaya message read --account <NAME> <ID>.
- No message content was retrieved; the tool reported status ok with exit_code 0 due to the pipeline behavior.

## Concepts
- Himalaya CLI
- email message reading
- CLI argument parsing
- unsupported option

_Importance: 2 · Confidence: 1_
