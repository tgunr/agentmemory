---
type: CommandRun
title: Code sign Categorize Panel Voice app and check TCC auth requests
description: Terminal command to resolve speech auth denial caused by missing code signature
resource: agentmemory://observation/obs_mwzf9z27_4e48f1a54a54
tags: ["code signing", "TCC (Transparency Consent and Control)", "macOS speech recognition permission", "ad-hoc signature", "commandrun"]
timestamp: 2026-11-27T20:17:00.607374+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

The agent signed the Categorize Panel Voice app with an ad-hoc code signature because speech authorization requests were being denied due to the app not being code-signed. The signing succeeded, replacing any existing signature, followed by signature verification and a TCC log inspection for recent auth requests. No errors occurred.

## Facts
- Ran codesign -s - --force --deep on /Users/davec/Applications/Categorize Panel Voice.app to apply an ad-hoc signature
- Output confirmed "replacing existing signature" with exit code 0 and no error
- Ran codesign -v verification and log show query for tccd AUTHREQ_ATTRIBUTION messages from the last 10 minutes
- Command duration was 1552 ms; task ID local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40

## Concepts
- code signing
- TCC (Transparency Consent and Control)
- macOS speech recognition permission
- ad-hoc signature

## Files
- `/Users/davec/Applications/Categorize Panel Voice.app`

_Importance: 5 · Confidence: 1_
