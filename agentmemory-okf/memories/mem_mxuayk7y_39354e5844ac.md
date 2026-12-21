---
type: Fact
title: # Fix CUA

source: hermes
session_id: local-7e21e0acdbe3f543be8ceb8a28aeb26e9ddd
description: # Fix CUA

source: hermes
session_id: local-7e21e0acdbe3f543be8ceb8a28aeb26e9ddd95342b58dc893c6b9c454a6b129a
resource: hermes://session/local-7e21e0acdbe3f543be8ceb8a28aeb26e9ddd95342b58dc893c6b9c454a
resource: agentmemory://memory/mem_mxuayk7y_39354e5844ac
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_d289b758"]
timestamp: 2026-12-19T10:56:59.438Z
source: agentmemory
strength: 7
---
# Content

# Fix CUA

source: hermes
session_id: local-7e21e0acdbe3f543be8ceb8a28aeb26e9ddd95342b58dc893c6b9c454a6b129a
resource: hermes://session/local-7e21e0acdbe3f543be8ceb8a28aeb26e9ddd95342b58dc893c6b9c454a6b129a

# Conversation

- **Session ID:** `local-7e21e0acdbe3f543be8ceb8a28aeb26e9ddd95342b58dc893c6b9c454a6b129a`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T19:44:33Z
- **Ended:** 2026-12-18T20:04:32Z
- **Messages:** 97
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_d289b758`
- **Tokens:** 214063 in / 25856 out

---

### 👤 User — 2026-12-18T19:45:13Z

# Kanban task t_d289b758: Fix CUA

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_d289b758

## Body
venv: uv lock exited 2: error: Failed to generate package metadata for `hermes-cua-spaces==0.4.0 @ editable+plugin-sources/cua-spaces-3ef0e37be4224dbe`
  cause: Distribution not found at: file:///home/davec/.hermes/installs/cbda1bed912cd098/environments/d1d5057fdb334336ac329e03ed23dd91/workspace/plugin-sources/cua-spaces-3ef0e37be4224dbe — retry, or run `hermes pm doctor`

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_0d4483fe (completed just now)
Lock, install and doctor are healthy: uv lock --check rc 0 (347 packages, md5 8f895cf886717fb96009337e1005dafd unchanged), hermes pm lock 'already current', pm install rc 0, pm doctor rc 0 with cua-driver 0.52.0 and no CUA errors. Runtime smoke passes on a real slim Linux VM Space (created, registered, exec rc 0, plugin SdkSpacesClient run/write/home/exit-code, cua do screenshot and launch+type+keyboard input verified), then the Space was deleted. One real finding: the Hermes terminal-backend integration fails on Hermes v1.0.6 with `CuaSpaceEnvironment._wrap_command() got an unexpected keyword argument 'cwd_fallback'` (upstream 0.4.1 has the same signature); with a 2-line patch in a workspace copy the same live-Space path passes and the plugin suite goes from 10 failed to 1 failed (the last failure is the host ~/.bashrc `exit` function, not CUA).
_metadata_: `{"artifacts_paths": ["/home/davec/.hermes/kanban/workspaces/t_0d4483fe/report.md", "/home/davec/.hermes/kanban/workspaces/t_0d4483fe/pytest-plugin.log", "/home/davec/.hermes/kanban/workspaces/t_0d4483fe/pytest-plugin-patched.log", "/home/davec/.hermes/kanban/workspaces/t_0d4483fe/smoke.log", "/home/davec/.hermes/kanban/workspaces/t_0d4483fe/smoke-after-install.log", "/home/davec/.hermes/kanban/workspaces/t_0d4483fe/smoke-space.log", "/home/davec/.hermes/kanban/workspaces/t_0d4483fe/smoke-environment.log", "/home/davec/.hermes/kanban/workspaces/t_0d4483fe/smoke-environment-patched.log", "/home/davec/.hermes/kanban/workspaces/t_0d4483fe/pm-doctor.log", "/home/davec/.hermes/kanban/workspaces/t_0d4483fe/pm-install.log", "/home/davec/.hermes/kanban/workspaces/t_0d4483fe/space-shot.png"], "integration": "FAIL by default: CuaSpaceEnvironment._wrap_command() missing cwd_fallback kwarg (plugin 0.4.0/0.4.1 vs Hermes core v1.0.6 terminal_backends/environment.py:746); PASSES against a live Space with a 2-line patch forwarding cwd_fallback", "live_space": "hermes-smoke-vm (linux slim VM, qemu) created, registered, used, then deleted; exec/screenshot/launch+type+key verified; plugin SdkSpacesClient attach/run/write/home/exit-code PASS", "lock": "current: uv lock --check rc0 (347 packages, pm uv 0.13.5); uv lock no-op md5 8f895cf886717fb96009337e1005dafd; hermes pm lock 'already current'", "notes": ["uv.lock targets python>=3.14 linux-x86_64 only; bare uv sync with 3.12 is refused by design, PM venv 3.14.9 is the supported interpreter", "container-kind Space creation fails for user davec: rootless podman lacks /etc/subuid+/etc/subgid entry (lchown /etc/gshadow: invalid argument); VM path works", "pytest venv is a test harness layered on PM site-packages (PM env has no pytest); patched copy stayed in the workspace, the installed plugin was not modified", "remaining patched
