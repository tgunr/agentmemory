---
type: FileRead
title: Read Remote Access Setup Guide
description: Reviewing documentation for Hermes WebUI remote access via Tailscale
resource: agentmemory://observation/obs_mt5gfim9_0704aaa36302
tags: ["remote access", "Tailscale", "LaunchAgent", "environment variables", "network binding", "fileread"]
timestamp: 2026-08-23T06:57:06.559752+00:00
source: agentmemory
session_id: 20260823_015520_096474
importance: 3
confidence: 1
---
# Summary

The agent retrieved the remote access setup guide for the hermes-agent. This document outlines the necessary steps to configure Tailscale, set up environment variables for security, and configure macOS LaunchAgents for persistence.

## Facts
- Hermes WebUI can be accessed remotely using Tailscale on port 8787
- Password authentication via HERMES_WEBUI_PASSWORD is mandatory for network exposure
- Server must bind to 0.0.0.0 to be accessible on the tailnet
- macOS auto-start is supported via LaunchAgents (.plist)
- Tailscale Serve can be used for HTTPS support

## Concepts
- remote access
- Tailscale
- LaunchAgent
- environment variables
- network binding

## Files
- `references/remote-access-setup.md`

_Importance: 3 · Confidence: 1_
