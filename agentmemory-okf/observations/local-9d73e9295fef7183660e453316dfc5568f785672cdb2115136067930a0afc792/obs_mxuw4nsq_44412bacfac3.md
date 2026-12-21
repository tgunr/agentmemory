---
type: CommandRun
title: Amazon sign-in timed out; session cookie not stored
description: amazon-access login failed after 480s and Keychain entry is missing
resource: agentmemory://observation/obs_mxuw4nsq_44412bacfac3
tags: ["interactive login timeout", "macOS Keychain credential storage", "session cookie persistence", "CLI authentication", "commandrun"]
timestamp: 2026-12-19T20:49:37.658434+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

The interactive Amazon login flow timed out after waiting 480 seconds for the user to complete sign-in, failing with exit code 3. A follow-up check confirmed no session.cookies entry exists in the macOS Keychain under service hermes-amazon. The login must be re-run interactively before any Amazon-dependent tooling can authenticate.

## Facts
- Command invoked: ~/.venvs/amazon-access/bin/amazon-access login --timeout 480
- Error output: "error: timed out after 480s waiting for sign-in; run the command again"
- Underlying CLI exit code was 3 (PIPESTATUS reported in output)
- Tool reported exit_code 0 for the shell wrapper, duration ~485s
- Keychain check `security find-generic-password -s hermes-amazon -a session.cookies` returned MISSING
- Terminal device was "user" with timeout 560s

## Concepts
- interactive login timeout
- macOS Keychain credential storage
- session cookie persistence
- CLI authentication

## Files
- `~/.venvs/amazon-access/bin/amazon-access`

_Importance: 5 · Confidence: 1_
