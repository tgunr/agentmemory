---
type: FileRead
title: Read electron-main.mjs bundled build (freshGatewayWsUrl + portal config)
description: Minified Electron main bundle, lines 22984-23003
resource: agentmemory://observation/obs_mt3don1w_6a1c5e4138ad
tags: ["Electron main process", "OAuth websocket ticket", "gateway websocket URL", "fileread"]
timestamp: 2026-08-21T20:04:41.008009+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

Inspected a slice of the bundled Electron main process around gateway websocket URL construction and Nous portal base URL resolution. The gateway URL logic branches on OAuth vs non-OAuth auth modes, minting a ticket for OAuth. Portal URL resolves from env vars with a default.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs (919331 bytes, 27877 lines)
- freshGatewayWsUrl(profile) awaits ensureBackend(profile); if authMode === "oauth" mints a gateway WS ticket and builds URL with ticket, else uses connection.wsUrl
- OAuth path calls mintGatewayWsTicket(baseUrl, headers), buildGatewayWsUrlWithTicket(baseUrl, ticket), rememberRemoteWsHeaders(wsUrl, headers)
- Non-OAuth path calls rememberRemoteWsHeaders(connection.wsUrl, connection.headers)
- DEFAULT_NOUS_PORTAL_URL = "https://portal.nousresearch.com"
- resolvePortalBaseUrl() uses env HERMES_PORTAL_BASE_URL then NOUS_PORTAL_BASE_URL then default, trimmed trailing slashes
- hasLivePortalSession() checks getOauthSession()

## Concepts
- Electron main process
- OAuth websocket ticket
- gateway websocket URL

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 2 · Confidence: 1_
