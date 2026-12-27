---
type: FileRead
title: Read ssh-connection.ts security and socket logic
description: /Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-connection.ts lines 121-223
resource: agentmemory://observation/obs_mtda4zd4_f27c21b845be
tags: ["SSH connection security", "secret redaction", "ControlMaster socket path", "SSH command options", "fileread"]
timestamp: 2026-08-28T18:23:06.758144+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

Read a segment of ssh-connection.ts covering SSH key-path validation, secret redaction patterns for logs/debug shares, ControlMaster socket path generation with macOS sun_path considerations, and base SSH option construction. This reveals how the desktop agent securely manages SSH connections and avoids leaking credentials.

## Facts
- Validates SSH key paths: rejects control characters and paths starting with a dash
- _REDACTIONS array redacts HERMES_DASHBOARD_SESSION_TOKEN, X-Hermes-Session-Token, Authorization Bearer, token/ticket query params, and SSH host secrets (user@host:SECRET)
- redactSecrets() applies all redaction regexes to input text
- controlSocketPath() hashes connection parts (ownershipId, scope, user, host, port, keyPath, fingerprint) via SHA-256, truncates to 16 hex chars, returns <id>.sock under a base dir
- defaultControlDir() uses ~/.hermes/desktop-ssh on POSIX (short per-user base to stay under macOS sun_path 104-byte limit) and os.tmpdir()/hermes-desktop-ssh on Windows
- baseSshOptions() builds ssh flags: ControlPath/ControlMaster=auto/ControlPersist for POSIX mux, plus BatchMode=yes, StrictHostKeyChecking=accept-new, ExitOnForwardFailure=yes, ConnectTimeout

## Concepts
- SSH connection security
- secret redaction
- ControlMaster socket path
- SSH command options

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-connection.ts`

_Importance: 3 · Confidence: 1_
