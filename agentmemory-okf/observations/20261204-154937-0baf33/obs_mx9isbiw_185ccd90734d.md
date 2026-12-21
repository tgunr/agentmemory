---
type: CommandRun
title: Tagged panel audit test failed on plist parse
description: Remote SSH verification run: 4 passed, 1 error
resource: agentmemory://observation/obs_mx9isbiw_185ccd90734d
tags: ["plistlib InvalidFileException", "extended attributes", "tagged files", "SSH remote testing", "Python 3.13", "commandrun"]
timestamp: 2026-12-04T21:52:57.176677+00:00
source: agentmemory
session_id: 20261204_154937_0baf33
importance: 4
confidence: 1
---
# Summary

A terminal command copied two Python files to a remote host and ran the tagged-file test suite against renderer-tagged.py. Four tests passed, but test_actual_tag_and_known_reason errored while reading an extended attribute as a plist. This suggests the tagged metadata xattr was not valid plist data and the tag-writing or test fixture needs inspection.

## Facts
- Terminal command tarred renderer-tagged.py and test_tagged.py from /tmp/hermes-verify-panel-audit to the same path on root@10.1.2.1 via SSH, then ran python3 /tmp/hermes-verify-panel-audit/test_tagged.py /tmp/hermes-verify-panel-audit/renderer-tagged.py.
- The remote test run executed 5 tests in 1.447 seconds; 4 tests passed and test_actual_tag_and_known_reason errored.
- The error occurred at test_tagged.py line 47 when calling plistlib.loads on the extended attribute value, raising plistlib.InvalidFileException: Invalid file.
- The failing assertion was checking the first two parsed tag entries, but the xattr data could not be parsed as a plist.

## Concepts
- plistlib InvalidFileException
- extended attributes
- tagged files
- SSH remote testing
- Python 3.13

## Files
- `/tmp/hermes-verify-panel-audit/test_tagged.py`
- `/tmp/hermes-verify-panel-audit/renderer-tagged.py`

_Importance: 4 · Confidence: 1_
