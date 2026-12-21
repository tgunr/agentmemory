---
type: Fact
title: # Test PopClip extension end-to-end on macOS

source: hermes
session_id: local-8
description: # Test PopClip extension end-to-end on macOS

source: hermes
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
resource: hermes://session/local-8e65b7d7d5d32fc93a69685
resource: agentmemory://memory/mem_mxvmwx8v_f8d195292655
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_cfb53eb2"]
timestamp: 2026-12-20T09:19:23.842Z
source: agentmemory
strength: 7
---
# Content

# Test PopClip extension end-to-end on macOS

source: hermes
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
resource: hermes://session/local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d

# Conversation

- **Session ID:** `local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d`
- **Source:** kanban
- **Model:** subq-savant-latest
- **Started:** 2026-12-19T12:27:15Z
- **Ended:** 2026-12-19T12:45:23Z
- **Messages:** 72
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2`
- **Tokens:** 175708 in / 27883 out

---

### 👤 User — 2026-12-19T12:28:46Z

# Kanban task t_cfb53eb2: Test PopClip extension end-to-end on macOS

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_cfb53eb2

## Body
Build/install the extension locally and test with PopClip on macOS. Cover: selected text, no selection plus clipboard content, empty clipboard, long text, endpoint unavailable, bad token, timeout, and successful send to a mock Hermes endpoint (and the real endpoint if credentials exist). Verify the payload matches the contract, there are no duplicate sends, and errors are visible but not disruptive. Record results in `popclip-hermes/TESTING.md` with exact steps and pass/fail status. Acceptance: all cases pass or have documented expected behavior; any blocker is filed as a concrete issue.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_910c8483 (completed just now)
Implemented the PopClip→Hermes action end to end. hermes.js captures the selection (or the clipboard via pasteboard.text, read-only) with trimming, validates endpoint/API key, builds POST /v1/runs (send) or /v1/chat/completions (ask) with Bearer auth, a per-invocation Idempotency-Key and optional X-Hermes-Session-Key, sends through PopClip's bundled axios with the mode timeout, and gives showSuccess / bar reply / actionable error feedback (401 → settings UI) without ever touching the text. lib/hermes-client.js now carries the transport-agnostic logic (request building, status→message mapping, one 429/503 retry honoring Retry-After with the same key, never retrying timeouts/5xx, redacted logging). Config.plist gained the contract options (conversation, mode, replyDisplay, stripWhitespace, model, provider, timeoutSeconds) and the README was rewritten for the implemented behavior. Verified offline: 37 checks pass (unit + the real entry point run under stubbed PopClip globals with a fake axios + live tests against the bundled mock Hermes server), plist schema validation passes, both JS files pass node --check. Only the PopClip UI install/run remains for the macOS E2E task.
_metadata_: `{"artifacts": ["/home/davec/.hermes/kanban/attachments/t_910c8483/Hermes.popclipext.zip"], "changed_files": ["Hermes.popclipext/hermes.js", "Hermes.popclipext/lib/hermes-client.js", "Hermes.popclipext/Config.plist", "Hermes.popclipext/README.md", "tools/smoke-test.js", "tools/validate-config.py", "tools/mock_hermes.py", "Hermes.popclipext.zip"], "decisions": {"entry_execution": "hermes.js is an async-arrow-wrapped action (PopClip's model) ending in `await main()`", "feedback": "send -> showSuccess; ask -> bar/paste/copy/silent per replyDisplay; failures showText + throw, 401 throws settingsRequiredError", "retry": "max one retry for 429/503 only, honoring Retry-After when <=5s, same Idempotency-Key; timeouts and other 5xx never retried", "secrets": "Authorization header never logged; debug line prints only method/url/body length/auth=set", "text_safety": "clipboard is only read, never written; failures preserve the original text", "transport": "PopClip-bundled axios over its XMLHttpRequest, injected into lib/hermes-client.js sendRequest so tests use fakes"}, "left_for_followup": ["load the bundle in PopClip on macOS and run the E2E matrix (t_cfb53eb2)", "user-facing install/config/troubleshooting README (t_73196033)", "the Hermes API server is not enabled on this host yet; deployment step docum
