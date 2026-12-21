---
type: Fact
title: # Document installation, configuration, and troubleshooting

source: hermes
sess
description: # Document installation, configuration, and troubleshooting

source: hermes
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
resource: hermes://session/local-47860c1e
resource: agentmemory://memory/mem_mxvmwgh6_4c5bd0826dc9
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_73196033"]
timestamp: 2026-12-20T09:19:02.332Z
source: agentmemory
strength: 7
---
# Content

# Document installation, configuration, and troubleshooting

source: hermes
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
resource: hermes://session/local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad

# Conversation

- **Session ID:** `local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad`
- **Source:** kanban
- **Model:** subq-savant-latest
- **Started:** 2026-12-19T12:27:15Z
- **Ended:** 2026-12-19T12:44:52Z
- **Messages:** 84
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_73196033`
- **Tokens:** 252734 in / 27468 out

---

### 👤 User — 2026-12-19T12:28:14Z

# Kanban task t_73196033: Document installation, configuration, and troubleshooting

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_73196033

## Body
Write `popclip-hermes/README.md` covering how to install the `.popclipext`, configure endpoint/token, use the action with selection and clipboard, security/privacy notes, and troubleshooting common failures (PopClip not showing the action, auth errors, network errors, clipboard permissions). Include a short architecture diagram or flow. Base it on the implemented behavior, not assumptions. Acceptance: a new macOS user can install and use the extension from the README alone; commands are copy-pasteable.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_910c8483 (completed just now)
Implemented the PopClip→Hermes action end to end. hermes.js captures the selection (or the clipboard via pasteboard.text, read-only) with trimming, validates endpoint/API key, builds POST /v1/runs (send) or /v1/chat/completions (ask) with Bearer auth, a per-invocation Idempotency-Key and optional X-Hermes-Session-Key, sends through PopClip's bundled axios with the mode timeout, and gives showSuccess / bar reply / actionable error feedback (401 → settings UI) without ever touching the text. lib/hermes-client.js now carries the transport-agnostic logic (request building, status→message mapping, one 429/503 retry honoring Retry-After with the same key, never retrying timeouts/5xx, redacted logging). Config.plist gained the contract options (conversation, mode, replyDisplay, stripWhitespace, model, provider, timeoutSeconds) and the README was rewritten for the implemented behavior. Verified offline: 37 checks pass (unit + the real entry point run under stubbed PopClip globals with a fake axios + live tests against the bundled mock Hermes server), plist schema validation passes, both JS files pass node --check. Only the PopClip UI install/run remains for the macOS E2E task.
_metadata_: `{"artifacts": ["/home/davec/.hermes/kanban/attachments/t_910c8483/Hermes.popclipext.zip"], "changed_files": ["Hermes.popclipext/hermes.js", "Hermes.popclipext/lib/hermes-client.js", "Hermes.popclipext/Config.plist", "Hermes.popclipext/README.md", "tools/smoke-test.js", "tools/validate-config.py", "tools/mock_hermes.py", "Hermes.popclipext.zip"], "decisions": {"entry_execution": "hermes.js is an async-arrow-wrapped action (PopClip's model) ending in `await main()`", "feedback": "send -> showSuccess; ask -> bar/paste/copy/silent per replyDisplay; failures showText + throw, 401 throws settingsRequiredError", "retry": "max one retry for 429/503 only, honoring Retry-After when <=5s, same Idempotency-Key; timeouts and other 5xx never retried", "secrets": "Authorization header never logged; debug line prints only method/url/body length/auth=set", "text_safety": "clipboard is only read, never written; failures preserve the original text", "transport": "PopClip-bundled axios over its XMLHttpRequest, injected into lib/hermes-client.js sendRequest so tests use fakes"}, "left_for_followup": ["load the bundle in PopClip on macOS and run the E2E matrix (t_cfb53eb2)", "user-facing install/config/troubleshooting README (t_73196033)", "the Hermes API server is not enabled on this host yet; deployment step documented in INTEGRATION.md"], "test_commands": ["python3 tools/validate-con
