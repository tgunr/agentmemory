---
type: CommandRun
title: Probe for Amazon tooling and keychain
description: Checked installed binaries, Amazon access config, macOS keychain, and available venvs.
resource: agentmemory://observation/obs_my1e92vl_0eb1f61dd31d
tags: ["Amazon access", "macOS keychain", "virtual environments", "commandrun"]
timestamp: 2026-12-24T10:03:33.969738+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

The probe checked for Amazon-related command-line tools and credential storage. Only the Hermes Amazon access config directory and several relevant virtual environments were found; no Amazon binaries or keychain entries were displayed.

## Facts
- `which amazon-access amazon-orders` returned no visible paths, suggesting those binaries are not on PATH.
- `/home/davec/.amazon-access` does not exist.
- `/home/davec/.hermes/amazon-access` exists and contains `config.toml` (795 bytes).
- `security dump-keychain` produced no Amazon-related output shown.
- Available venvs include `amazon-access`, `amz-readonly`, and `whisper`.

## Concepts
- Amazon access
- macOS keychain
- virtual environments

## Files
- `/home/davec/.hermes/amazon-access/config.toml`

_Importance: 3 · Confidence: 1_
