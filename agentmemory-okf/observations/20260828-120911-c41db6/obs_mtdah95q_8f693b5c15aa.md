---
type: FileRead
title: Read SSH connection security and socket code
description: Lines 121-223 of ssh-connection.ts
resource: agentmemory://observation/obs_mtdah95q_8f693b5c15aa
tags: ["SSH connection", "secret redaction", "ControlMaster socket multiplexing", "fileread"]
timestamp: 2026-08-28T18:32:39.323060+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Read the SSH connection module showing secret redaction patterns, control socket path hashing for stable ControlMaster reuse, and SSH option construction. The code is security-conscious about preventing secrets from reaching logs and handles macOS socket path length limits.

## Facts
- SSH key path validation rejects control characters and paths starting with a dash
- _REDACTIONS array redacts HERMES_DASHBOARD_SESSION_TOKEN, X-Hermes-Session-Token, Authorization Bearer, token/ticket query params, and secrets in SSH host fields
- redactSecrets() applies redaction regexes sequentially to input text
- controlSocketPath() hashes identity parts to a 16-char hex socket id via sha256 for ControlMaster reuse
- defaultControlDir() uses ~/.hermes/desktop-ssh on POSIX and os.tmpdir on Windows due to macOS 104-byte sun_path limit
- baseSshOptions() builds ControlMaster/ControlPath/ControlPersist mux options plus BatchMode, StrictHostKeyChecking=accept-new, ExitOnForwardFailure, ConnectTimeout

## Concepts
- SSH connection
- secret redaction
- ControlMaster socket multiplexing

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-connection.ts`

_Importance: 5 · Confidence: 1_
