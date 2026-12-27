---
type: file_edit
title: Update Kilo config apple-fm baseURL to localhost:8001
description: Switched Hermes aux provider endpoint and cleaned temp files
resource: agentmemory://observation/obs_mujtzwhs_7557dd44857a
tags: ["Kilo config", "Hermes aux provider", "Apple FM", "launchd daemon", "baseURL", "file_edit"]
timestamp: 2026-09-27T13:05:21.468011+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 5
confidence: 1
---
# Summary

The Kilo configuration's apple-fm (Hermes aux) provider endpoint was switched from 127.0.0.1:8101 to localhost:8001 to match the local Apple FM launchd daemon port. A stale process was terminated and temporary proxy/dump files were cleaned up.

## Facts
- Edited ~/.config/kilo/kilo.jsonc replacing http://127.0.0.1:8101/v1 with http://localhost:8001/v1
- Line 599 comment: Hermes aux provider "apple-fm": local Apple FM launchd daemon on :8001
- Line 605 baseURL now http://localhost:8001/v1
- Killed process 90844
- Removed /tmp/fm-proxy.py, /tmp/kilo-req-dump.json, and /tmp/kilo-resp-dump.json

## Concepts
- Kilo config
- Hermes aux provider
- Apple FM
- launchd daemon
- baseURL

## Files
- `~/.config/kilo/kilo.jsonc`

_Importance: 5 · Confidence: 1_
