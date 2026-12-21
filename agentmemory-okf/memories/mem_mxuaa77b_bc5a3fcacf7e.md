---
type: Fact
title: # Chage phone number

source: hermes
session_id: local-1b0ca11dc03142c28e9bc3b37
description: # Chage phone number

source: hermes
session_id: local-1b0ca11dc03142c28e9bc3b3735b0666e8d6ea945bb6f2c4b77b53951a5bfb9a
resource: hermes://session/local-1b0ca11dc03142c28e9bc3b3735b0666e8d6ea945bb6f2c
resource: agentmemory://memory/mem_mxuaa77b_bc5a3fcacf7e
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_32793af7"]
timestamp: 2026-12-19T10:38:02.852Z
source: agentmemory
strength: 7
---
# Content

# Chage phone number

source: hermes
session_id: local-1b0ca11dc03142c28e9bc3b3735b0666e8d6ea945bb6f2c4b77b53951a5bfb9a
resource: hermes://session/local-1b0ca11dc03142c28e9bc3b3735b0666e8d6ea945bb6f2c4b77b53951a5bfb9a

# Conversation

- **Session ID:** `local-1b0ca11dc03142c28e9bc3b3735b0666e8d6ea945bb6f2c4b77b53951a5bfb9a`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T23:37:34Z
- **Ended:** 2026-12-18T23:44:00Z
- **Messages:** 9
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_32793af7`
- **Tokens:** 29619 in / 2396 out

---

### 👤 User — 2026-12-18T23:38:07Z

# Kanban task t_32793af7: Chage phone number

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_32793af7

## Body
The web site for https://carltoncrafted.com should be changed to 9365043330 and all the voice menus changed to "Carlton Crafted" on voip,ms account,

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_9a871617 (completed 1h ago)
Crawled the whole site (home, contact, about, coming-soon, designs, signs, wall, sitemap, admin login) plus the two Apache trees behind it and found every phone number: the live site already shows 936-504-3330 with `tel:9365043330` on /pages/contact.php (the only real number anywhere); the old 726-999-1835 appears nowhere in the webroot, HTML, structured data, or rendered DOM. The one stale number was in the non-live legacy RapidWeaver copy at /var/www/html/cc/pages/contact.php: `(936) 442-0811` — I replaced it with `(936) 504-3330` / `tel:9365043330` (backup kept at /var/backups/carltoncrafted/contact.php.bak-20261218162020, php -l clean). A full re-scan of /alpha/sites/cc, /alpha/sites/cc-admin, /var/www/html/cc and the /panels render cache now finds zero old numbers and only 9365043330.
_metadata_: `{"backups": ["/var/backups/carltoncrafted/contact.php.bak-20261218162020"], "changed_files": ["/var/www/html/cc/pages/contact.php (legacy RW copy, not the live docroot)"], "live_site": "https://carltoncrafted.com/pages/contact.php -> <a href=\"tel:9365043330\">936-504-3330</a>; no other page renders a phone number", "not_reached": ["Google Business Profile listing (per skill it still shows (726) 999-1835) - outside the website, needs the business.google.com dashboard", "VoIP/MS voice menus - covered by sibling task t_ffa2872e"], "old_number": "726-999-1835: zero occurrences in /alpha/sites/cc, cc-admin, /var/www/html, /panels cache or any crawled page", "placeholder": "555-123-4567 on contact.php is the form-field example hint, not a real number", "verification": "recursive scan across all webroots + full crawl of 21 internal URLs; only 9365043330 remains", "worker_session_id": "local-3ac6f494be552d0e14dbdffabf861dc8dcbf3ab60c91c1680d15394024927640"}`

### t_9ed4c11f (completed just now)
Website PASS: 120 crawled URLs plus desktop DOM and 390px mobile view show zero old numbers; the only tel: link is contact.php -> tel:9365043330. Phone system mostly PASS: real synthetic calls with DTMF, recorded and transcribed, prove both IVRs, every key path, invalid/timeout handling and both after-hours greetings say "Carlton Crafted"; but the old line 7269991835 is dead (time condition 1 points at a nonexistent 'ivr' context, caller hears silence). Filed follow-ups t_c0664614 (dead route) and t_f621ea90 (outbound CID still 7269991835). Real handset/PSTN calls and the Teams console were not testable from this machine.
_metadata_: `{"artifacts": ["/home/davec/.hermes/kanban/attachments/t_9ed4c11f/VERIFICATION.md"], "followups": ["t_c0664614: fix dead 7269991835 inbound route", "t_f621ea90: outbound CID still 7269991835 on voipms trunk/outbound route + leftover CARLTON TC test context"], "method": "fresh browser-use session (desktop DOM + 390px iframe mobile view), full-site crawl script, PBX AMI synthetic calls with DTMF + MixMonitor recording, faster-whisper transcription of installed prompts and captured audio", "not_testable": ["real handse
