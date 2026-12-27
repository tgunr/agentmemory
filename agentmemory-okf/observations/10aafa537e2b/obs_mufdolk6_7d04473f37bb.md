---
type: CommandRun
title: Located Hermes web UI build integration in CLI
description: Grep results from ~/.hermes/hermes-agent across gateway, tui_gateway, and hermes_cli excluding tests
resource: agentmemory://observation/obs_mufdolk6_7d04473f37bb
tags: ["Hermes agent CLI", "web UI build", "build stamp and content hash", "build lock file", "Python CLI integration", "commandrun"]
timestamp: 2026-09-24T10:17:35.520832+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

The grep identified several places where the Hermes CLI builds the web UI, mainly in hermes_cli/main_web_build.py and update/dashboard commands. This shows the web UI build is orchestrated through a stamp/hash check, a lock file, and the PROJECT_ROOT/web directory. It is relevant for understanding CLI startup, update flows, and dashboard behavior around web UI readiness.

## Facts
- Search command grepped for webui, web_ui, and web-ui in Python files under gateway/, tui_gateway/, and hermes_cli/, excluding tests and limiting output to 30 lines.
- hermes_cli/main_web_build.py defines web UI build helpers including _web_ui_build_needed, _compute_web_ui_content_hash, _web_ui_stamp_path, _write_web_ui_build_stamp, _build_web_ui, and _do_build_web_ui.
- Build stamp path is get_hermes_home() / web-ui-build-stamp.json; _build_web_ui uses PROJECT_ROOT/.web_ui_build.lock and calls _do_build_web_ui.
- _do_build_web_ui checks for web/package.json and _web_ui_build_needed(web_dir) before building, and writes a build stamp via _write_web_ui_build_stamp.
- hermes_cli/update_cmd_deps.py line 619, hermes_cli/update_cmd_zip.py line 480, and hermes_cli/update_cmd.py line 1500 invoke _build_web_ui on PROJECT_ROOT / web.
- hermes_cli/main_dashboard.py imports _build_web_ui and calls it with fatal=True for PROJECT_ROOT / web at lines 958 and 979; hermes_cli/main.py line 846 imports _build_web_ui.
- hermes_cli/web_server_files.py line 101 notes a git install or bind-mounted checkout, such as the hermes-webui image, in the context of web server files.

## Concepts
- Hermes agent CLI
- web UI build
- build stamp and content hash
- build lock file
- Python CLI integration

## Files
- `~/.hermes/hermes-agent/hermes_cli/main_web_build.py`
- `~/.hermes/hermes-agent/hermes_cli/update_cmd_deps.py`
- `~/.hermes/hermes-agent/hermes_cli/update_cmd_zip.py`
- `~/.hermes/hermes-agent/hermes_cli/update_cmd.py`
- `~/.hermes/hermes-agent/hermes_cli/main_dashboard.py`
- `~/.hermes/hermes-agent/hermes_cli/main.py`
- `~/.hermes/hermes-agent/hermes_cli/web_server_files.py`

_Importance: 3 · Confidence: 1_
