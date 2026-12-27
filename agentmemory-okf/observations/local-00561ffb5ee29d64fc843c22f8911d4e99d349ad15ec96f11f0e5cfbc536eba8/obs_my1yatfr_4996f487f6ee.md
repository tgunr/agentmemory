---
type: CommandRun
title: Search for HERMES password env vars; read webapp_sign_in.py
description: Repo has no HERMES_WEB_PASSWORD/HERMES_LOCAL_PASSWORD references; explored sign-in gate logic
resource: agentmemory://observation/obs_my1yatfr_4996f487f6ee
tags: ["webapp sign-in gate", "cookie session binding", "browser credential generation", "native app OAuth tokens", "HMAC-SHA256 cookie", "commandrun"]
timestamp: 2026-12-24T19:24:47.367970+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 5
confidence: 1
---
# Summary

Ran git grep for two HERMES password env vars (both absent) and read the first 80 lines of webapp_sign_in.py to understand the sign-in gate. The module explains how gateway Webapp logins bind to a browser session token via an HMAC cookie, how native app tokens are persisted separately, and that the standalone dashboard is unaffected.

## Facts
- No occurrences of HERMES_WEB_PASSWORD in the hermes-agent repository
- No occurrences of HERMES_LOCAL_PASSWORD in the hermes-agent repository
- hermes_cli/webapp_sign_in.py documents the gateway Webapp sign-in gate binding mechanism
- On the gateway Webapp with the gate engaged, a successful cookie login sets cookie hermes_webapp_signin_<gateway>, the hex HMAC-SHA256 of "webapp-sign-in" keyed with the browser session token from web_server._SESSION_TOKEN (stored in gateway home by gateway.webapp_listener)
- <gateway> is derived via cookie_gateway from a digest of the gateway home, so multiple gateways on one hostname keep separate logins and leave the standalone dashboard's alone
- A request that passes records the browser credential generation (hermes_cli.browser_credential) on request.state.webapp_sign_in; minted socket tickets carry that generation and are tracked via web_session_sockets.track, closing at sign-out
- The standalone dashboard never sets or checks the binding
- Provider tokens presented alone (Bearer, ?token=, /auth/native/refresh) bypass the binding; on the gated Webapp a provider token works alone only where no browser login can hold it
- Native app sign-in (RFC 8252) uses /auth/native/token then /auth/native/refresh; token digests are kept in RECORD_PATH under the gateway home (app.state.webapp_home) so native apps stay signed in across restarts and sign-outs
- The deployment session token HERMES_DASHBOARD_SESSION_TOKEN works as bearer/?token while the session-token provider is registered, with no refresh (access_token_works_alone)

## Concepts
- webapp sign-in gate
- cookie session binding
- browser credential generation
- native app OAuth tokens
- HMAC-SHA256 cookie

## Files
- `hermes_cli/webapp_sign_in.py`

_Importance: 5 · Confidence: 1_
