---
type: FileRead
title: Read methods_tools.py lines 14-58
description: Hermes agent TUI gateway command methods
resource: agentmemory://observation/obs_mtfapvck_4e690ca76adb
tags: ["Shell argument substitution and quoting (shlex.quote)", "Method decorator pattern (@method)", "Battery status monitoring for TUI status bar", "Sustitución de argumentos de shell y comillado", "fileread"]
timestamp: 2026-08-30T04:14:53.678111+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

Read a section of methods_tools.py showing shell argument substitution logic and a battery status method. The substitution function carefully handles quoted and bare $1/$@ placeholders using shlex.quote to avoid shell escaping bugs. The system.battery method provides status-bar battery info with graceful degradation when no battery is present.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- File size: 102851 bytes, total lines: 2643, read truncated at line 58
- Function _substitute_quick_command_args replaces $1/$@ with shell-quoted args using shlex.quote
- $1 = whole arg as one argument; $@ = each word as separate argument for subcommand-style scripts
- Quoted forms ("$1", '$1') are replaced before bare forms to prevent nested quote issues
- @method("system.battery") returns battery status: available, percent, plugged, category
- Battery read uses agent.battery module (battery_category, read_battery); available:false means no battery or read failure
- TUI only polls battery while the battery indicator is enabled

## Concepts
- Shell argument substitution and quoting (shlex.quote)
- Method decorator pattern (@method)
- Battery status monitoring for TUI status bar
- Sustitución de argumentos de shell y comillado

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
