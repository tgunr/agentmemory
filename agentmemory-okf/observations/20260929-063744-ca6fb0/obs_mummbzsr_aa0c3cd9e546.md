---
type: file_edit
title: Add pyenv dependency re-exec to dxf-colorize
description: Patch to /Users/davec/usr/bin/dxf-colorize adding a dependency bootstrap helper
resource: agentmemory://observation/obs_mummbzsr_aa0c3cd9e546
tags: ["dependency bootstrap", "os.execv re-exec", "pyenv 3.13.2", "ezdxf matplotlib numpy", "DXF colorization script", "file_edit"]
timestamp: 2026-09-29T11:54:07.225389+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 5
confidence: 1
---
# Summary

A patch added a dependency bootstrap to the dxf-colorize script so it automatically switches to the pyenv Python that has ezdxf, matplotlib, and numpy available. This prevents failures when the script is launched from shells where python3 resolves to the system interpreter lacking the required packages.

## Facts
- Added a `_ensure_deps()` function and called it immediately after the import block in /Users/davec/usr/bin/dxf-colorize.
- The helper attempts to import ezdxf, matplotlib, and numpy; on ImportError it re-execs via ~/.pyenv/versions/3.13.2/bin/python3 when that path exists and differs from the current executable.
- Re-exec uses os.execv with [_py] + sys.argv, preserving original command-line arguments.
- Rationale: background/agent shells may resolve python3 to /usr/bin/python3 without matplotlib, while the pyenv 3.13.2 environment has all dependencies installed.

## Concepts
- dependency bootstrap
- os.execv re-exec
- pyenv 3.13.2
- ezdxf matplotlib numpy
- DXF colorization script

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 5 · Confidence: 1_
