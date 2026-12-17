---
type: Fact
title: # WebPage Login

source: hermes
session_id: local-817e64e68086bdeb78a0a4f19fe1c1
description: # WebPage Login

source: hermes
session_id: local-817e64e68086bdeb78a0a4f19fe1c1a506f45e21f108e61360c2a2eaa0362a53
resource: hermes://session/local-817e64e68086bdeb78a0a4f19fe1c1a506f45e21f108e61360c2
resource: agentmemory://memory/mem_mxpzrvmf_d2cf4f1a7613
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_b2baca7c"]
timestamp: 2026-12-16T10:33:06.306Z
source: agentmemory
strength: 7
---
# Content

# WebPage Login

source: hermes
session_id: local-817e64e68086bdeb78a0a4f19fe1c1a506f45e21f108e61360c2a2eaa0362a53
resource: hermes://session/local-817e64e68086bdeb78a0a4f19fe1c1a506f45e21f108e61360c2a2eaa0362a53

# Conversation

- **Session ID:** `local-817e64e68086bdeb78a0a4f19fe1c1a506f45e21f108e61360c2a2eaa0362a53`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-15T15:23:26Z
- **Ended:** 2026-12-15T15:29:05Z
- **Messages:** 8
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_b2baca7c`
- **Tokens:** 37072 in / 1076 out

---

### 👤 User — 2026-12-15T15:23:36Z

# Kanban task t_b2baca7c: WebPage Login

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_b2baca7c

## Body
Create a forgot passwored for the login page to permit first use and reset of password by sending email to admin@carltontc.con. Email shoud provide link back to new password for the admin.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_12c0beb7 (completed 28m ago)
Forgot/reset password UI is complete and verified in production: forgot link + request form with generic success, /reset-password/ page with token kept out of HTML/logs, inline + server validation, busy states, success banner on login, expired/reused-token recovery, and mobile/keyboard checks. Fixed a missing script include on the request form and pointed the emailed reset link at the working /reset-password/ page.
_metadata_: `{"artifacts": ["/Users/davec/.hermes/kanban/attachments/t_12c0beb7/verify-reset-ui.md"], "changed_files": ["/alpha/sites/cc/admin/forgot-password.php (added reset-password.js include)", "/alpha/sites/cc/.htaccess (SetEnv CC_RESET_PAGE_PATH /reset-password/)", "/alpha/sites/cc-admin/README.md (documented production reset page path)"], "side_effects_restored": "Happy-path test changed the admin password and created two admin sessions on pve; config.php restored byte-for-byte from pre-test ZFS snapshot autosnap_2026-12-15_14:00:03_hourly, reset tokens cleared, probe sessions removed. Login with probe password now fails.", "tests_run": "php /alpha/sites/cc/auth/auth.test.php -> 23 passed, 0 failed; php /alpha/sites/cc/auth/mail.test.php -> 54 passed, 0 failed; php -l on changed file", "verified": "Production https://carltoncrafted.com: forgot form generic success known+unknown, inline email error with aria-invalid and focus, busy state; reset page 302 strips token to session, token absent from HTML/JS, mismatch and min-length inline errors, short password rejected server-side without consuming token, happy path 302 /admin/login.php?reset=1 with banner, reused token shows invalid message + request-new-email link; 390px no horizontal overflow on all three pages; keyboard order cc-new->cc-confirm->submit->back; no analytics on reset pages.", "worker_session_id": "local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f"}`

### t_3060a0ca (completed 57m ago)
Built and deployed the reusable reset-email template + mail transport (auth/mail-lib.php) and wired it into cc_auth_send_reset_email(): subject 'Reset your Carlton TC password', plain-text and HTML bodies, reset link from the configured public base URL, expiry note. Production base URL is now https://carltoncrafted.com via .htaccess SetEnv; forged Hosts are ignored. Failures stay a generic 200 and are logged without link or token. mail.test.php 54/54 and auth.test.php 23/23 pass on pve; Mailpit caught the real email and its token was accepted by the live endpoint. Real delivery to admin@carltontc.com succeeded through the Google Workspace SMTP relay (pve's IP is PBL-blocked).
_metadata_: `{"artifacts": ["/Users/davec/.hermes/kanban/attachments/t_3060a0ca/reset-email-preview.html", "/Users/davec/.hermes/kanban/attachments/t_3060a0ca/reset-email-preview.txt"], "changed_files": ["/alpha/sites/cc/auth/mail-lib.php (new: template, MIME builder, SMTP client, mail() fallback, redacting logger)", "/alpha/sites/cc/a
