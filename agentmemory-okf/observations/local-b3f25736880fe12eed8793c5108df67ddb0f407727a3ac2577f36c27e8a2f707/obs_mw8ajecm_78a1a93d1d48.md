---
type: Observation
title: Updated samba-mount-access skill with NFC rename script
description: Skill management wrote scripts/nfc_rename.py and references/unicode-filenames.md, then patched the skill; lint advisories returned.
resource: agentmemory://observation/obs_mw8ajecm_78a1a93d1d48
tags: ["Unicode NFC/NFD normalization", "SMB/Samba filename encoding and macOS filesystem compatibility", "Python byte paths and os.scandir", "rsync vanished file error exit code 3", "Hermes skill authoring conventions and lint rules", "observation"]
timestamp: 2026-11-08T20:34:35.489203+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 6
confidence: 1
---
# Summary

The samba-mount-access skill was expanded with a Python helper that fixes decomposed NFD filenames on a macOS SMB server, addressing rsync "file has vanished" exit 3 failures caused by NFC/NFD mismatch. The skill also gained a unicode-filenames reference and patches, with advisory lint findings about description length, shell-tool prose, and an oversized SKILL.md body.

## Facts
- Created scripts/nfc_rename.py: renames NFD decomposed filenames to NFC on the SMB share host so macOS clients can resolve names; scans byte paths via os.scandir so stored names are read exactly.
- Script also strips U+FFFD replacement characters plus the combining mark that belonged to them, collapses double spaces, strips whitespace, and uses "unnamed" as fallback; logs mappings to /tmp/nfc-renames.tsv and always exits 0.
- Usage: python3 nfc_rename.py ROOT [--apply] or python3 nfc_rename.py --dirs FILE [--apply]; --dirs mode processes listed directories only for speed on huge trees; skips when a target exists and reports size MATCH or DIFFER instead of clobbering.
- Wrote references/unicode-filenames.md inside skill samba-mount-access and applied two patch operations to the skill.
- Lint advisories (non-blocking): description is 102 chars but the index shows 60 and clips routing signal; prose references cat (should name read_file) and ls (should name search_files target='files').
- SKILL.md body is 24,248 chars (~6,062 tokens), oversized for always-on loading; guidance is to keep always-on rules around 200 lines and move topic depth into references/<topic>.md linked from the body.

## Concepts
- Unicode NFC/NFD normalization
- SMB/Samba filename encoding and macOS filesystem compatibility
- Python byte paths and os.scandir
- rsync vanished file error exit code 3
- Hermes skill authoring conventions and lint rules

## Files
- `scripts/nfc_rename.py`
- `references/unicode-filenames.md`

_Importance: 6 · Confidence: 1_
