---
type: Fact
title: # Implement the fix for Reveal in Finder in the admin backend

source: hermes
se
description: # Implement the fix for Reveal in Finder in the admin backend

source: hermes
session_id: local-bbc2bdd7e97fca943f693e9b2ffcd1fcbe92b84576a9e87e22cfbb1970a61912
resource: hermes://session/local-bbc2bd
resource: agentmemory://memory/mem_mxu7ls8o_1f257391da63
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_1bacba1e"]
timestamp: 2026-12-19T09:23:05.147Z
source: agentmemory
strength: 7
---
# Content

# Implement the fix for Reveal in Finder in the admin backend

source: hermes
session_id: local-bbc2bdd7e97fca943f693e9b2ffcd1fcbe92b84576a9e87e22cfbb1970a61912
resource: hermes://session/local-bbc2bdd7e97fca943f693e9b2ffcd1fcbe92b84576a9e87e22cfbb1970a61912

# Conversation

- **Session ID:** `local-bbc2bdd7e97fca943f693e9b2ffcd1fcbe92b84576a9e87e22cfbb1970a61912`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-16T16:07:49Z
- **Ended:** 2026-12-16T22:42:15Z
- **Messages:** 30
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_1bacba1e`
- **Tokens:** 56312 in / 9958 out

---

### 👤 User — 2026-12-16T16:08:03Z

# Kanban task t_1bacba1e: Implement the fix for Reveal in Finder in the admin backend

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_1bacba1e

## Body
Goal: Make the admin Reveal in Finder action reliably open the containing folder for the selected file, with clear errors when it cannot.

Context: Use the trace from the reproduction task and the findings from the integration audit (both available as parent task outputs).

Approach:
- Fix the root cause(s) identified: correct path resolution (absolute, normalized, decoded), safe argument passing (no string-concatenated shell commands), and proper exit-code/stderr handling around the macOS reveal call.
- Validate the requested path server-side: confirm it exists and is within allowed roots before revealing it, and return a clear 4xx for invalid input.
- Return a meaningful error response (message plus log entry) when the reveal subprocess fails, instead of silently succeeding.
- Keep the change minimal and scoped to this feature; do not refactor unrelated code.

Acceptance criteria:
- Reveal in Finder works for filenames containing spaces, unicode and quotes.
- Invalid or non-existent paths return a clear error, not a 200.
- Subprocess failures are logged with stderr and surfaced to the UI.
- Diff is limited to the reveal feature and its helpers.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_c98240bd (completed just now)
Audited the macOS reveal integration end to end with no source changes: the dominant defect is deployment (no helper listening on 127.0.0.1:8765 on the browser Mac, none installed on pro.local, no LaunchAgent anywhere), plus category-card selections returning 400 no_path, an origin prefix-match bypass (https://carltoncrafted.com.evil.com accepted), missing subprocess/HTTP timeouts, backslash filename mishandling, and a lexical containment check in the missing-file branch. Quotes/spaces/unicode/shell metacharacters, exit-code+stderr handling, traversal/NUL rejection, symlink escape for existing files, and the Linux-side guard were verified OK; the report recommends a per-Mac Aqua LaunchAgent, honest root/permission errors, argv-only invocation with a timeout, exact origin matching, and real error statuses.
_metadata_: `{"artifacts": ["/Users/davec/.hermes/kanban/attachments/t_c98240bd/reveal-audit.md", "/Users/davec/.hermes/kanban/attachments/t_c98240bd/reveal-audit-paths.py", "/Users/davec/.hermes/kanban/attachments/t_c98240bd/reveal-audit-serve.sh"], "environment": {"agent_host": "Mini.local", "designs_mount": "/Volumes/design (smbfs) = /beta/design", "gui_host": "pro.local", "web_server": "pve (Linux, PHP-FPM www-data)", "www_data_can_read_designs_root": false}, "no_source_changes": true, "primary_defects": ["helper not deployed/running on GUI Mac", "category-card selections resolve no_path (400)", "origin allow-list prefix match accepts https://carltoncrafted.com.evil.com", "no subprocess/HTTP timeouts", "backslash in filename split as path separator", "missing-file branch checks containment lexically (symlinked parent can open outside root)"], "root_cause": "no helper is running on the browser Mac (127.0.0.1:8765); helper absent on pro.local, present-but-stopped on Mini.local, no LaunchAgent on either", "side_effects": ["real open/open -R calls on Mini.local (Finder may have opened)
