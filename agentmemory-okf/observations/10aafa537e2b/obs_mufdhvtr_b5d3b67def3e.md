---
type: CommandRun
title: HERMES_SESSION_PLATFORM grep in session_context.py
description: Grep in the Hermes agent checkout found platform environment variable handling lines
resource: agentmemory://observation/obs_mufdhvtr_b5d3b67def3e
tags: ["Hermes agent", "environment variable resolution", "gateway session context", "platform fallback", "commandrun"]
timestamp: 2026-09-24T10:12:22.236310+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

A grep in the Hermes agent checkout located HERMES_SESSION_PLATFORM references in gateway/session_context.py. The surrounding code shows it is part of session environment handling and serves as a fallback for platform resolution related to gateway versus CLI/TUI surfaces. This clarifies how the session platform is determined.

## Facts
- The grep command completed with exit code 0 and matched HERMES_SESSION_PLATFORM in gateway/session_context.py at lines 41, 182, and 194.
- Line 41 includes HERMES_SESSION_PLATFORM in a list of session-related environment variables alongside HERMES_SESSION_SOURCE and HERMES_SESSION_CHAT_ID.
- Line 182 contains a comment indicating surfaces that are not a human chat channel, with the gateway binding HERMES_SESSION_PLATFORM and CLI/TUI also mentioned.
- Line 194 resolves platform using os.getenv("HERMES_PLATFORM") or get_session_env("HERMES_SESSION_PLATFORM", ""), giving HERMES_PLATFORM precedence over the session platform variable.

## Concepts
- Hermes agent
- environment variable resolution
- gateway session context
- platform fallback

## Files
- `~/.hermes/hermes-agent/gateway/session_context.py`

_Importance: 2 · Confidence: 1_
