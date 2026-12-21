---
type: CommandRun
title: Amazon-access login timed out; no cookies stored
description: CLI browser sign-in did not complete within 300s and no session cookie entry exists in keychain
resource: agentmemory://observation/obs_mxuvtfqx_05c35fc9d2b0
tags: ["CLI authentication", "sign-in timeout", "macOS keychain credential storage", "session cookies", "amazon-access login", "PIPESTATUS exit code handling", "commandrun"]
timestamp: 2026-12-19T20:40:54.009824+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 6
confidence: 1
---
# Summary

The amazon-access authentication attempt never completed: the CLI polled for sign-in for the full 300 seconds, then exited with code 3, and the macOS keychain lookup for the hermes-amazon session.cookies entry reported MISSING. The login step is therefore still unsatisfied and must be re-run (likely with the user actually completing the browser flow) before any Amazon-dependent task can proceed.

## Facts
- Ran ~/.venvs/amazon-access/bin/amazon-access login --timeout 300 in the user's terminal with timeout 420.
- CLI output: "error: timed out after 300s waiting for sign-in; run the command again" and exit=3 (PIPESTATUS[0]); the outer harness reported exit_code 0 because of the tail pipe.
- Duration was 306847 ms, consistent with the full 300s sign-in wait expiring.
- Keychain check `security find-generic-password -s hermes-amazon -a session.cookies` returned MISSING, so no session cookies are stored.
- No manual user interaction confirmed the login attempt during the window.

## Concepts
- CLI authentication
- sign-in timeout
- macOS keychain credential storage
- session cookies
- amazon-access login
- PIPESTATUS exit code handling

## Files
- `~/.venvs/amazon-access/bin/amazon-access`

_Importance: 6 · Confidence: 1_
