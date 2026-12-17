---
type: Fact
title: # End-to-end test the admin password reset flow

source: hermes
session_id: loca
description: # End-to-end test the admin password reset flow

source: hermes
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
resource: hermes://session/local-252e2e2bbf021afb46d2
resource: agentmemory://memory/mem_mxpyks7b_b8e3a63d8fc0
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_ceef76c5"]
timestamp: 2026-12-16T09:59:12.803Z
source: agentmemory
strength: 7
---
# Content

# End-to-end test the admin password reset flow

source: hermes
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
resource: hermes://session/local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7

# Conversation

- **Session ID:** `local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-15T14:57:20Z
- **Ended:** 2026-12-15T15:28:28Z
- **Messages:** 129
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_ceef76c5`
- **Tokens:** 92962 in / 60120 out

---

### 👤 User — 2026-12-15T14:57:34Z

# Kanban task t_ceef76c5: End-to-end test the admin password reset flow

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_ceef76c5

## Body
Goal: verify the whole flow end to end before calling it done.
Steps: with the stack running, request a reset for admin@carltontc.com, capture the email in the local mail catcher, open the link, set a new password, confirm login with the new password, confirm the old password fails, confirm the link cannot be reused, and confirm an expired token shows the friendly error. Also verify an unknown email returns the same generic message.
Tooling: use the project test runner for an automated integration test where possible (HTTP client plus a fake mail transport) plus one manual walkthrough.
Acceptance criteria: automated test covers the happy path, reuse, and expiry; a short summary of results and any bugs filed is posted on the parent card.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_12c0beb7 (completed 2m ago)
Forgot/reset password UI is complete and verified in production: forgot link + request form with generic success, /reset-password/ page with token kept out of HTML/logs, inline + server validation, busy states, success banner on login, expired/reused-token recovery, and mobile/keyboard checks. Fixed a missing script include on the request form and pointed the emailed reset link at the working /reset-password/ page.
_metadata_: `{"artifacts": ["/Users/davec/.hermes/kanban/attachments/t_12c0beb7/verify-reset-ui.md"], "changed_files": ["/alpha/sites/cc/admin/forgot-password.php (added reset-password.js include)", "/alpha/sites/cc/.htaccess (SetEnv CC_RESET_PAGE_PATH /reset-password/)", "/alpha/sites/cc-admin/README.md (documented production reset page path)"], "side_effects_restored": "Happy-path test changed the admin password and created two admin sessions on pve; config.php restored byte-for-byte from pre-test ZFS snapshot autosnap_2026-12-15_14:00:03_hourly, reset tokens cleared, probe sessions removed. Login with probe password now fails.", "tests_run": "php /alpha/sites/cc/auth/auth.test.php -> 23 passed, 0 failed; php /alpha/sites/cc/auth/mail.test.php -> 54 passed, 0 failed; php -l on changed file", "verified": "Production https://carltoncrafted.com: forgot form generic success known+unknown, inline email error with aria-invalid and focus, busy state; reset page 302 strips token to session, token absent from HTML/JS, mismatch and min-length inline errors, short password rejected server-side without consuming token, happy path 302 /admin/login.php?reset=1 with banner, reused token shows invalid message + request-new-email link; 390px no horizontal overflow on all three pages; keyboard order cc-new->cc-confirm->submit->back; no analytics on reset pages.", "worker_session_id": "local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f"}`

### t_3060a0ca (completed 31m ago)
Built and deployed the reusable reset-email template + mail transport (auth/mail-lib.php) and wired it into cc_auth_send_reset_email(): subject 'Reset your Carlton TC password', plain-text and HTML bodies, reset link from the configured public base URL, expiry note. Production base URL is now https://carltoncrafted.com via .htaccess SetEnv; forged Hosts are ignored. Failures stay a generic 200 and are logged without link or to
