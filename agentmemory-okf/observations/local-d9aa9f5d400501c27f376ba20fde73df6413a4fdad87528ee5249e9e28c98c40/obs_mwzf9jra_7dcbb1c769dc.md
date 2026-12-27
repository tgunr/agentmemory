---
type: CommandRun
title: Checked macOS TCC and speech recognition permission logs
description: Post-tool-call observation from terminal command investigating TCC denials
resource: agentmemory://observation/obs_mwzf9jra_7dcbb1c769dc
tags: ["TCC (Transparency, Consent, and Control)", "macOS system logs", "tccd authorization", "speech recognition permissions", "log show", "commandrun"]
timestamp: 2026-11-27T20:16:40.774859+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

Ran a log query to check for TCC permission denials and speech recognition issues. The tccd process showed normal security/trust evaluation activity and a TCCAccessRequest for msgID 874.55805 with authValue=2 and authReason=2, but no explicit denied speech or microphone events were found. The client process pid 874 terminated or cancelled its XPC connection.

## Facts
- Command: log show --predicate 'process == "CategorizePanel" OR process == "tccd"' --last 5m --style compact | grep -i "categori\|speech\|microphone\|denied\|TCC\|authorization" | tail -20
- Duration: 2005ms, exit_code: 0, is_error: false
- tccd[688] logged repeated SecTrustCopyAppleTrustAnchors, SecKeyVerifySignature, and SecTrustEvaluateIfNecessary security events
- AUTHREQ_RESULT: msgID=874.55805, authValue=2, authReason=2, error=(null)
- TCCAccessRequest reply: function=TCCAccessRequest, msgID=874.55805
- Client process pid 874 cancelled connection or exited
- No speech recognition or microphone denial matches appeared in filtered output

## Concepts
- TCC (Transparency, Consent, and Control)
- macOS system logs
- tccd authorization
- speech recognition permissions
- log show

_Importance: 4 · Confidence: 1_
