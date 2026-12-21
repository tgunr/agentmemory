---
type: Fact
title: # Validate CUA install and smoke-test its runtime

source: hermes
session_id: lo
description: # Validate CUA install and smoke-test its runtime

source: hermes
session_id: local-8d2aefee1446a035ee43729d49aae4a8ffd48297c9e18bc62dc1855a38ccc6db
resource: hermes://session/local-8d2aefee1446a035ee
resource: agentmemory://memory/mem_mxub441q_4a0dce4d5081
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_0d4483fe"]
timestamp: 2026-12-19T11:01:18.285Z
source: agentmemory
strength: 7
---
# Content

# Validate CUA install and smoke-test its runtime

source: hermes
session_id: local-8d2aefee1446a035ee43729d49aae4a8ffd48297c9e18bc62dc1855a38ccc6db
resource: hermes://session/local-8d2aefee1446a035ee43729d49aae4a8ffd48297c9e18bc62dc1855a38ccc6db

# Conversation

- **Session ID:** `local-8d2aefee1446a035ee43729d49aae4a8ffd48297c9e18bc62dc1855a38ccc6db`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T18:53:36Z
- **Ended:** 2026-12-18T19:49:15Z
- **Messages:** 240
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_0d4483fe`
- **Tokens:** 137615 in / 100608 out

---

### 👤 User — 2026-12-18T18:54:15Z

# Kanban task t_0d4483fe: Validate CUA install and smoke-test its runtime

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_0d4483fe

## Body
Goal: confirm the repaired CUA environment is usable, not just lockable.

Context: the original failure was `uv lock` exiting 2 because the editable `hermes-cua-spaces` distribution could not be found. The lockfile has been repaired by the preceding task.

Approach:
- Re-run `uv lock` and the install/sync step in the affected workspace.
- Run `hermes pm doctor` and confirm no CUA-related errors remain.
- Execute a minimal CUA smoke test that exercises its core API/macOS automation path without requiring a full end-to-end workflow.
- Capture commands, outputs, and any remaining warnings.

Acceptance criteria: lock and install succeed, doctor reports the CUA environment healthy, and the smoke test completes with a clear pass/fail result and logs.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_b724207b (completed just now)
No source or lock change was needed: the live (selected) CUA workspace's uv.lock is already current and valid — pm's uv 0.13.5 `uv lock --check` resolves 347 packages (rc 0), `uv lock` is a no-op (md5 8f895cf886717fb96009337e1005dafd unchanged), `hermes pm lock` reports "already current; nothing written", and the editable hermes-cua-spaces entry points at an existing valid checkout. I reproduced the original failure in scratch: it occurs when a fresh candidate generation's seeded uv.lock still names the default-home member path (cua-spaces-3ef0e37be4224dbe) while a plugin-selection change makes another home's copy the folded representative (different sha256 member key); the failing candidates were then deleted by the failure cleanup, which is why the reported path no longer existed. No stale references remain anywhere under ~/.hermes.
_metadata_: `{"artifacts_paths": ["/home/davec/.hermes/profiles/systems/cache/scratch/repro3", "/home/davec/.hermes/profiles/systems/cache/scratch/repro2"], "changes": "none (empty diff: plugin source, pyproject.toml, uv.lock, PM state untouched)", "editable_entry": "hermes-cua-spaces 0.4.0 -> editable plugin-sources/cua-spaces-3ef0e37be4224dbe (dir exists, valid hatchling pyproject)", "installed_metadata": "direct_url.json + .pth both point at 785ea79c.../workspace/plugin-sources/cua-spaces-3ef0e37be4224dbe", "pm_lock": "already current with pyproject.toml; nothing written", "repro": "scratch/repro3 reproduces identical uv error by renaming member to ctc key while keeping seeded uv.lock; scratch/repro2 shows missing dir with unchanged name does not error", "root_cause": "uv.lock seeded from previous generation referenced editable member plugin-sources/cua-spaces-3ef0e37be4224dbe (sha256 of default-home plugin path); after a plugin-selection change another home's copy became the folded representative (member key f976afd2f419971c/8d0dcd7768bbee9e), so the fresh candidate workspace had no such path -> uv 'Distribution not found'; candidates deleted by failure cleanup", "stale_sweep": "no d1d5057f/0a590ec8 references in ~/.hermes; facts.json -> live env; no dangling locks/leases", "unrelated": "hermes pm doctor still reports python digest mismatch (pre-existing)", "uv_lock_check": "347 packages, rc 0 (pm uv 0.13.5, env 785ea79c2a7d4789b61d648728f3b29e/workspace)", "uv_lo
