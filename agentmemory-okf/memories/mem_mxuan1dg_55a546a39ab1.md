---
type: Fact
title: # The website admin function "Reveal in Finder" is not working it needs to be fi
description: # The website admin function "Reveal in Finder" is not working it needs to be fixed

source: hermes
session_id: local-51d13e578c701ba563a7e5f0c08f4f0eb065017358f8f37e5ab268fb80058046
resource: hermes:
resource: agentmemory://memory/mem_mxuan1dg_55a546a39ab1
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_95fa86c8"]
timestamp: 2026-12-19T10:48:01.891Z
source: agentmemory
strength: 7
---
# Content

# The website admin function "Reveal in Finder" is not working it needs to be fixed

source: hermes
session_id: local-51d13e578c701ba563a7e5f0c08f4f0eb065017358f8f37e5ab268fb80058046
resource: hermes://session/local-51d13e578c701ba563a7e5f0c08f4f0eb065017358f8f37e5ab268fb80058046

# Conversation

- **Session ID:** `local-51d13e578c701ba563a7e5f0c08f4f0eb065017358f8f37e5ab268fb80058046`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-16T20:27:29Z
- **Ended:** 2026-12-16T20:39:35Z
- **Messages:** 31
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_95fa86c8`
- **Tokens:** 89645 in / 8240 out

---

### 👤 User — 2026-12-16T20:27:44Z

# Kanban task t_95fa86c8: The website admin function "Reveal in Finder" is not working it needs to be fixed

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_95fa86c8

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_0b12f0cb (completed just now)
Added a 25-test regression suite for the Reveal-in-Finder helper (tests/selection/reveal-helper.test.py): path resolution/normalisation, mocked reveal subprocess argv/failure/timeout, and the real HTTP handler with a fake `open`. It passes 25/25 on the fixed helper and fails 9 tests against the pre-fix backup, proving the revert check. Manual UI scenarios verified against the real helper and Finder: normal file and spaces-in-name reveal the right folder, missing file opens the containing folder with an explanation, and an outside-root path is rejected with a readable error plus a server-side 400 log entry.
_metadata_: `{"changed_files": ["/Volumes/alpha/sites/cc/tests/selection/reveal-helper.test.py"], "manual_ui_scenarios": {"1_normal_file": "ok; Finder front window .../Art_Nouveau/", "2_spaces_in_name": "ok; full name intact; Finder front window .../Tree_Art/", "3_missing_file": "ok with explanation; opened containing folder .../Art_Nouveau/", "4_outside_root": "error 'path is outside the designs root ...'; Finder not opened; helper log HTTP 400"}, "notes": ["UI run used a mirror of the exact deployed admin scripts (sha256 identical) because no signed-in pve admin session exists headlessly; attempt-1 pve session was gone (encrypted sessions, no admin login)", "no non-ASCII filenames in the designs share, so unicode NFC/NFD is covered by the automated test only", "pro.local helper LaunchAgent still needs one interactive bootstrap"], "revert_check": "REVEAL_HELPER=reveal-in-finder.bak-20261216-120813 -> 9 failures, exit 1", "test_artifact_sha256": "266616cf6f790f64f7a0a7219ca8482f16027722cd4d106bb7c0ab010c4b3c23", "tests_run": ["cd /Volumes/alpha/sites/cc && python3 tests/selection/reveal-helper.test.py -> Ran 25 tests, OK (exit 0)", "same suite against pre-fix backup helper -> Ran 25 tests, FAILED (failures=9), exit 1"], "worker_session_id": "local-66587c1c59a16005d91660dcbac0d0e923424ede51b7fd70d22e084eaedcc328"}`

### t_1bacba1e (completed 2h ago)
Fixed the reveal feature at all three layers: the Mac helper (path handling, containment, category-card ids, root/permission errors, subprocess timeout+stderr logging, exact origin matching, bounded HTTP), the PHP resolver mirror (same logic, argv-only proc_open with timeout/stderr), and the JS bridge (20s abort timeout, distinct helper_timeout, real helper messages). Verified with 34 helper checks, 9 bridge checks, 18/18 existing JS tests, 15 PHP resolver checks and 20/20 existing PHP render tests; files deployed to pve (www-data) and the helper installed on mini and pro. Remaining: the pro.local LaunchAgent is written but must be bootstrapped from an interactive session, and the end-to-end UI check is the child task t_0b12f0cb.
_metadata_: `{"artifacts": ["/Users/davec/.hermes/kanban/attachments/t_1bacba1e/reveal-in-finder.diff", "/Users/davec/.hermes/kanban/attachments/t_1bacba1e/designs-paths.php.diff", "/Users/davec/.hermes/kanban/attachments/t_1bacba1e/reveal-in-finder.js.diff", "/Users/davec/.hermes/kanban/attachments/t_1bacba1e/actions-popup.js.diff"], "changed_
