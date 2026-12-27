---
type: CommandRun
title: Implement tag CRUD and feedback precedence for image classifier
description: Task t_5dcb6595: implement in imgtagplus-fork after correcting prior read assumptions
resource: agentmemory://observation/obs_muq3lm1f_042225f400dd
tags: ["tag CRUD", "feedback precedence", "XMP metadata", "image classification", "pytest", "similarity-based rescanning", "path safety", "Python", "commandrun"]
timestamp: 2026-10-01T22:20:47.953378+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 8
confidence: 1
---
# Summary

The agent queried kanban task t_5dcb6595 and prior comments, then corrected comment #7 because it had wrongly described the test suite and module contents. It settled on implementing in the fork where taxonomy contracts and parent decisions point, adding greenfield CRUD, persistence, precedence, and scan-sink logic rather than assuming shared modules. This matters because sibling task t_f8d7ce26 depends on the fork's feedback artifacts and the implementation must follow the verified architecture.

## Facts
- Task t_5dcb6595 requires CRUD for derived and user tags on scanned assets, persisting user actions without losing the original analyzer result, validating category names and asset identifiers, representing additions/overrides/deletions, feeding confirmed user feedback into future scans via similarity or learned lookup or category priors, and tests for CRUD, restart persistence, feedback precedence, and influence on subsequent scans.
- Implementation decided in fork /Users/davec/Desktop/DXF/imgtagplus-fork on branch feature/classification, not original /Users/davec/Desktop/DXF/imgtagplus on main; parents t_d99dd92e and t_5054147f committed to the fork, taxonomy files exist only there (commit 2f735fc), and sibling t_f8d7ce26 consumes feedback_for_future_scans from the fork.
- Fork server.py is 550 lines with no sandbox code and no FEEDBACK_NS/write_feedback_tags; metadata.py is 148 lines with no feedback namespace; tags.py is a static CLIP vocabulary list only, with no TagsDB or precedence logic, so CRUD is greenfield and the agent must add persistence and path-safety itself.
- Fork server.py endpoint inventory: middleware 160, / 187, /api/browse 211, /api/images 245, /api/image 283, /api/models 305, /api/system 311, /api/status 317, /api/stop 323, /health 337, /api/tag 342, /api/stream 470, /api/logs/download 532; no tag-CRUD endpoints exist.
- tests/test_server_tagging.py is an existing passing suite of 226 lines covering job lifecycle, security headers, SSE, browse, and image records, not pre-staged failing TDD tests; new CRUD tests should go in tests/test_tag_crud.py.
- Contract files CATEGORY_TAXONOMY.md and CATEGORY_CONFIG.yaml define a 4-tier precedence: user_confirmed highest, then override, then unvetted, then derived, with feedback artifacts applied at scan time.
- Plan: add tags CRUD in tags.py, persistence bridge in metadata.py, precedence in tagger.py, and scan-sink wiring in scanner.py/server.py, then run tests/test_tag_crud.py until green and run full pytest; environment is .venv with pytest 9.1.1.
- The fork has 15 uncommitted files while the original has 30.

## Concepts
- tag CRUD
- feedback precedence
- XMP metadata
- image classification
- pytest
- similarity-based rescanning
- path safety
- Python

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tags.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/metadata.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tagger.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/scanner.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/conftest.py`
- `/Users/davec/Desktop/DXF/imgtagplus/original`

_Importance: 8 · Confidence: 1_
