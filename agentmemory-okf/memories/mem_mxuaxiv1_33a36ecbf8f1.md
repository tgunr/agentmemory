---
type: Fact
title: # Implement the fix for Reveal in Finder in the admin backend #2

source: hermes
description: # Implement the fix for Reveal in Finder in the admin backend #2

source: hermes
session_id: local-79a6a0ea858af0b2edd8d5e22bcb7a1e9d5a65a213a54361d955052fc4840a83
resource: hermes://session/local-79a
resource: agentmemory://memory/mem_mxuaxiv1_33a36ecbf8f1
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_1bacba1e"]
timestamp: 2026-12-19T10:56:10.825Z
source: agentmemory
strength: 7
---
# Content

# Implement the fix for Reveal in Finder in the admin backend #2

source: hermes
session_id: local-79a6a0ea858af0b2edd8d5e22bcb7a1e9d5a65a213a54361d955052fc4840a83
resource: hermes://session/local-79a6a0ea858af0b2edd8d5e22bcb7a1e9d5a65a213a54361d955052fc4840a83

# Conversation

- **Session ID:** `local-79a6a0ea858af0b2edd8d5e22bcb7a1e9d5a65a213a54361d955052fc4840a83`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-16T16:46:46Z
- **Ended:** 2026-12-16T22:57:42Z
- **Messages:** 30
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_1bacba1e`
- **Tokens:** 122753 in / 8901 out

---

### 👤 User — 2026-12-16T16:46:59Z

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

## Prior attempts on this task
### Attempt 1 — crashed (default, 2026-12-16 10:07, 38m ago)
_error_: pid 39784 exited with code 130 [owner admission settled interrupted] Worker's last output: 'Session: local-bbc2bdd7e97fca943f693e9b2ffcd1fcbe92b84576a9e87e22cfbb1970a61912 Kanban owner refused: Kanban owner silent for 189s: Gateway draining: update_paused'
_metadata_: `{"attempt_note": "owner admission settled interrupted", "claimer": "Mini.local:8318", "exit_code": 130, "exit_kind": "nonzero_exit", "pid": 39784, "retry_status": "ready", "worker_output": "Session: local-bbc2bdd7e97fca943f693e9b2ffcd1fcbe92b84576a9e87e22cfbb1970a61912 Kanban owner refused: Kanban owner silent for 189s: Gateway draining: update_paused"}`

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_c98240bd (completed 39m ago)
Audited the macOS reveal integration end to end with no source changes: the dominant defect is deployment (no helper listening on 127.0.0.1:8765 on the browser Mac, none installed on pro.local, no LaunchAgent anywhere), plus category-card selections returning 400 no_path, an origin prefix-match bypass (https://carltoncrafted.com.evil.com accepted), missing subprocess/HTTP timeouts, backslash filename mishandling, and a lexical containment check in the missing-file branch. Quotes/spaces/unicode/shell metacharacters, exit-code+stderr handling, traversal/NUL rejection, symlink escape for existing files, and the Linux-side guard were verified OK; the report recommends a per-Mac Aqua LaunchAgent, honest root/permission errors, argv-only invocation with a timeout, exact origin matching, and real error statuses.
_metadata_: `{"artifacts": ["/Users/davec/.hermes/kanban/attachments/t_c98240bd/reveal-audit.md", "/Users/davec/.hermes/kanban/attachments/t_c98240bd/reveal-audit-paths.py", "/Users/davec/.hermes/kanban/attachments/t_c98240bd/reveal-audit-serve.sh"], "environment": {"agent_host": "Mini.local", "designs_mount": "/Volumes/design (smbfs) = /beta/design", "gui_host": "pro.lo
