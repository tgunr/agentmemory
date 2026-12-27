---
type: CommandRun
title: Inspect Amazon Chrome cookies and hermes-amazon keychain items
description: Terminal query of Chrome Cookies SQLite DB and macOS Keychain for amazon-related credentials
resource: agentmemory://observation/obs_my1gqofs_b4bdd0cb591b
tags: ["Chrome cookie SQLite storage", "macOS Keychain inspection", "Amazon session tokens", "hermes-amazon", "heredoc script execution", "commandrun"]
timestamp: 2026-12-24T11:13:14.296095+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 7
confidence: 1
---
# Summary

The agent inspected the local Chrome cookie database for amazon.com domains and cross-checked the macOS Keychain for hermes-amazon service entries. The results show active Amazon session cookies and several keychain-stored account items tied to hermes-amazon, indicating the environment holds live session and HMAC/audit material. This matters for understanding authentication state and potential secrets handling in the workspace.

## Facts
- Copied ~/Library/Application Support/Google/Chrome/Default/Cookies to a temp SQLite DB and queried rows where host_key LIKE '%amazon%', ordered by last_update_utc desc
- Found .amazon.com cookies: x-main and __Secure-id_dbp created 2026-12-24 10:45, plus session-token, session-id, session-id-time, sess-at-main, sst-main, at-main, ubid-main, i18n-prefs, lc-main, sso-state-main created 2026-12-21 16:13 and last accessed 2026-12-24 10:45:39; www.amazon.com csm-hit and .www.amazon.com rx also present
- Chrome directory listing includes Default profile and many default data files (ActorSafetyLists, BrowserMetrics, Crashpad, etc.)
- Keychain grep for 'hermes-amazon' returned svce=hermes-amazon items with acct values confirm.hmac_key, audit.chain_key, session.cookies, and session.meta; cdat timestamps 20261219201303Z and 20261224111156Z
- Command ran with exit code 0 but was flagged for heredoc script execution and auto-approved

## Concepts
- Chrome cookie SQLite storage
- macOS Keychain inspection
- Amazon session tokens
- hermes-amazon
- heredoc script execution

## Files
- `~/Library/Application Support/Google/Chrome/Default/Cookies`

_Importance: 7 · Confidence: 1_
