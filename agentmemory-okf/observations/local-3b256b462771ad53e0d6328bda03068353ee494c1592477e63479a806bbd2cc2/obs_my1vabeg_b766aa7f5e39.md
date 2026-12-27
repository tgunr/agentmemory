---
type: CommandRun
title: Himalaya email read failed due unsupported --preview
description: Attempted to read Gmail messages 114993 and 114990 with himalaya; both failed before content output.
resource: agentmemory://observation/obs_my1vabeg_b766aa7f5e39
tags: ["Himalaya CLI", "terminal command", "email message reading", "argument parsing error", "commandrun"]
timestamp: 2026-12-24T18:00:25.144647+00:00
source: agentmemory
session_id: local-3b256b462771ad53e0d6328bda03068353ee494c1592477e63479a806bbd2cc2
importance: 1
confidence: 1
---
# Summary

A terminal command attempted to preview two Gmail messages via the Himalaya CLI, but the installed version rejected --preview as an unexpected argument. Both message reads failed before returning content, so the intended email reading was not accomplished.

## Facts
- Command used: /opt/homebrew/bin/himalaya message read 114993 --account gmail --preview 2>&1 | head -40; echo ===; /opt/homebrew/bin/himalaya message read 114990 --account gmail --preview 2>&1 | head -30
- Both himalaya invocations returned: error: unexpected argument '--preview' found
- CLI suggested using '-- --preview' to pass it as a value and showed usage: himalaya message read --account NAME ID
- No message content was returned for message IDs 114993 or 114990; pipeline exit_code was 0 despite errors.

## Concepts
- Himalaya CLI
- terminal command
- email message reading
- argument parsing error

_Importance: 1 · Confidence: 1_
