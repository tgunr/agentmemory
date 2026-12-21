---
type: CommandRun
title: Inspect imgtagplus repo structure and pending diff
description: Grepped app.py for tagging/sidecar symbols and reviewed git status/diff stats
resource: agentmemory://observation/obs_muq1tqx2_cd794e631d16
tags: ["git diff --stat", "sidecar XMP metadata", "image tagging pipeline", "argument parsing / argparse", "code refactor across modules", "module import structure", "commandrun"]
timestamp: 2026-10-01T21:31:08.291413+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

A reconnaissance command in the imgtagplus-fork repo confirmed that tagging lives in imgtagplus/app.py (using TAGS from imgtagplus.tags and write_xmp from imgtagplus.metadata) while the assumed imgtagplus/analyzer.py module does not exist. The git diff shows a broad in-progress refactor concentrated in tags.py and metadata.py, with corresponding CLI, server, docs, and test updates, suggesting tag metadata logic was consolidated into tags.py.

## Facts
- imgtagplus/analyzer.py does not exist (grep reported "No such file or directory")
- imgtagplus/app.py line 26 imports write_xmp from imgtagplus.metadata; line 30 imports TAGS from imgtagplus.tags
- app.py defines _tag_with(tagger, image_path, args) -> list[tuple[str, float]], _format_runtime(seconds) -> str, _prompt_on_error, and run(args, progress_callback=None) -> int
- _tag_with passes tags=TAGS and max_tags=args.max_tags to the tagger; different taggers need different args (CLIP takes tags/threshold)
- app.py ~line 215 comments about tagging a temporary PNG then writing the sidecar against it; line 251 calls write_xmp(
- Working tree has 17 modified files, 727 insertions and 407 deletions vs HEAD; no untracked files or staged changes
- Largest changes: imgtagplus/tags.py (+460 lines), imgtagplus/metadata.py (+196 lines), imgtagplus/cli.py (-100 lines net)
- Modified files include CONTRIBUTING.md, README.md, SPEC.md, docs/API.md, docs/ARCHITECTURE.md, docs/OPERATIONS.md, imgtagplus/{cli,metadata,server,tags,tui}.py, imgtagplus/static/{index.html,main.js} and tests/test_cli.py, test_server_browse.py, test_server_images.py, test_server_tagging.py
- This is the repo at /Users/davec/Desktop/DXF/imgtagplus-fork

## Concepts
- git diff --stat
- sidecar XMP metadata
- image tagging pipeline
- argument parsing / argparse
- code refactor across modules
- module import structure

## Files
- `imgtagplus/app.py`
- `imgtagplus/tags.py`
- `imgtagplus/metadata.py`
- `imgtagplus/cli.py`
- `imgtagplus/server.py`
- `imgtagplus/tui.py`
- `imgtagplus/static/index.html`
- `imgtagplus/static/main.js`
- `tests/test_cli.py`
- `tests/test_server_browse.py`
- `tests/test_server_images.py`
- `tests/test_server_tagging.py`
- `docs/API.md`
- `docs/ARCHITECTURE.md`
- `docs/OPERATIONS.md`
- `SPEC.md`
- `README.md`
- `CONTRIBUTING.md`

_Importance: 4 · Confidence: 1_
