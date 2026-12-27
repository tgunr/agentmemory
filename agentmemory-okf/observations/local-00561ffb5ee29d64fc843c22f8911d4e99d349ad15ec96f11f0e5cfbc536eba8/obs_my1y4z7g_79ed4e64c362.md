---
type: FileRead
title: Read Hermes config.yaml and .env key inventory
description: Inspected dashboard, webapp, plugins, and environment variable names
resource: agentmemory://observation/obs_my1y4z7g_79ed4e64c362
tags: ["Hermes configuration", "environment variables", "dashboard auth", "webapp deployment", "fileread"]
timestamp: 2026-12-24T19:20:14.908509+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 4
confidence: 1
---
# Summary

Inspected portions of the Hermes configuration and enumerated environment variable names from .env. The read revealed dashboard/webapp settings, installed plugins, search and computer-use backends, plus which secret-bearing env keys exist. No secret values were captured.

## Facts
- Read /home/davec/.hermes/config.yaml at offsets 200 and 1240
- Dashboard basic_auth uses username admin with redacted password_hash and secret; session_ttl_seconds 0
- webapp enabled on host 127.0.0.1 port 9120 with public_url https://hermes.polymicro.net
- web backend brave-free with use_gateway true; x_search model grok-4.20-reasoning
- Installed default plugins: google, hermes-mobile-app-connector, qqbot, weixin
- context engine compressor; computer_use backend cua
- backup enabled with keep 5, interval 168h, stale_after_days 14
- Env file contains keys for terminal, browser, email, search, agentmemory, confluence, redmine, gemini, hermes auth, cloudflare, elevenlabs, gmail app password, and others; several marked as secrets

## Concepts
- Hermes configuration
- environment variables
- dashboard auth
- webapp deployment

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/.env`

_Importance: 4 · Confidence: 1_
