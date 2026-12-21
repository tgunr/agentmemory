---
type: Fact
title: # Inventory and classify MCP servers in mini:~/MCP_Local

source: hermes
session
description: # Inventory and classify MCP servers in mini:~/MCP_Local

source: hermes
session_id: local-0aa8dbf5b097e2dc608b2c8e60bb358975905e6f9e54e30fe7bf9c3f030704ff
resource: hermes://session/local-0aa8dbf5b09
resource: agentmemory://memory/mem_mxu9mjyc_cabf8f4b0aca
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_dd4ebcfb"]
timestamp: 2026-12-19T10:19:39.155Z
source: agentmemory
strength: 7
---
# Content

# Inventory and classify MCP servers in mini:~/MCP_Local

source: hermes
session_id: local-0aa8dbf5b097e2dc608b2c8e60bb358975905e6f9e54e30fe7bf9c3f030704ff
resource: hermes://session/local-0aa8dbf5b097e2dc608b2c8e60bb358975905e6f9e54e30fe7bf9c3f030704ff

# Conversation

- **Session ID:** `local-0aa8dbf5b097e2dc608b2c8e60bb358975905e6f9e54e30fe7bf9c3f030704ff`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T20:12:08Z
- **Ended:** 2026-12-18T20:26:15Z
- **Messages:** 54
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_dd4ebcfb`
- **Tokens:** 176096 in / 27131 out

---

### 👤 User — 2026-12-18T20:12:42Z

# Kanban task t_dd4ebcfb: Inventory and classify MCP servers in mini:~/MCP_Local

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_dd4ebcfb

## Body
Goal: produce a complete manifest of the MCP servers under ~/MCP_Local on the Mac mini and classify each as MAC_ONLY or PORTABLE.

Approach:
1. SSH to the Mac mini as the account that owns ~/MCP_Local. Treat each top-level directory as one server (note any loose files or shared helpers).
2. For each server read README, package.json, pyproject.toml, requirements.txt, start scripts, and launchd plists. Grep for macOS-only markers: osascript, AppleScript, /Applications, .app bundles, Homebrew-only paths, pbcopy/pbpaste, `darwin` platform checks, launchd.
3. Record for each server: name, runtime and version (node/python/uv/venv), install command, start command, port(s), env vars and secret file paths, MAC_ONLY vs PORTABLE with evidence, and the exact Hermes config entry (key/command/url) currently referencing it.
4. Save the result as ~/mcp_manifest.json plus a human-readable mcp_manifest.md on the mini, and copy both into the task workspace.

Acceptance: every item classified with concrete evidence (file/line) for MAC_ONLY calls; manifest covers runtime, start command, ports, env vars, and current Hermes entry per server; nothing moved or modified.

## Prior attempts on this task
### Attempt 1 — crashed (default, 2026-12-18 13:59, 12m ago)
_error_: pid 3627781 exited with code 1 [managed worker lost: managed_worker_hello_timeout] Worker's last output: 'g request for url (https://github.com/KittenML/KittenTTS/releases/download/0.8.1/kittentts-0.8.1-py3-none-any.whl) cause: client error (Connect) cause: tcp connect error cause: Connection refused (os error 111) — retry, or run `hermes pm doctor`; running with the previous dependencies — run `hermes update` to finish it Session: local-a3d1df351eb56531396fb4031a8d247f255216fa1d94674edb39597f19bcb457'
_metadata_: `{"attempt_note": "managed worker lost: managed_worker_hello_timeout", "claimer": "pve:2235991", "exit_code": 1, "exit_kind": "nonzero_exit", "pid": 3627781, "retry_status": "ready", "worker_lost": {"bound": false, "claim_lock": "pve:2235991", "pid": null, "reason": "managed_worker_hello_timeout", "run_id": 143}, "worker_output": "g request for url (https://github.com/KittenML/KittenTTS/releases/download/0.8.1/kittentts-0.8.1-py3-none-any.whl) cause: client error (Connect) cause: tcp connect error cause: Connection refused (os error 111) — retry, or run `hermes pm doctor`; running with the previous dependencies — run `hermes update` to finish it Session: local-a3d1df351eb56531396fb4031a8d247f255216fa1d94674edb39597f19bcb457"}`

## Recent work by @default
- t_d289b758 — Fix CUA (2026-12-18 13:59, 12m ago): Fixed the real CUA defect: cua-spaces 0.4.0's CuaSpaceEnvironment._wrap_command() rejected the cwd_fallback kwarg Hermes v1.0.6 execute() passes, so every terminal-tool command failed with TypeError. 
- t_0d4483fe — Validate CUA install and smoke-test its runtime (2026-12-18 13:44, 28m ago): Lock, install and doctor are healthy: uv lock --check rc 0 (347 packages, md5 8f895cf886717fb96009337e1005dafd unchanged), hermes pm lock 'already current', pm install rc 0, pm doctor rc 0 with cua-dr
- t_0c4ea34f — New Phone number for https://carltoncrafted.com (2026-12-16 16:26, 1d ago): New Carlton Crafted number 936-504-3330 is live: voip.ms DID routed through the FreePBX trunk into its own time condition (Mon-Fri 09:00-18:00, identical to the parent's) with Carlton Crafted IVR/anno
- t_8a444d78 — A
