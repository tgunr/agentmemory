---
type: CommandRun
title: Compared Python interpreter hashes and sizes across venvs
description: Investigated candidate interpreters including hermes tools python-3.14.7
resource: agentmemory://observation/obs_muur9b0o_ae9e157eb609
tags: ["Python interpreter sha256 comparison", "venv symlink vs real binary", "hermes tools python-3.14.7", "pyenv 3.13.2", "commandrun"]
timestamp: 2026-10-05T04:34:09.286485+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to compare sha256 hashes, file sizes, and string contents of several Python interpreter binaries across user venvs, pyenv, and hermes tools. Confirmed .venv/bin/python and pyenv 3.13.2 are identical stock interpreters, while hermes tools python-3.14.7 is a tiny symlink. No hermes-specific modifications found in the venv python binary.

## Facts
- /Users/davec/.venv/bin/python and /Users/davec/.pyenv/versions/3.13.2/bin/python3.13 share identical sha256: 24d14c0cea5bfb67438c79f45b6acdbd3301a451a0c224bf1a237ed643e0d21d
- /Users/davec/.venv/bin/python is 50 bytes (symlink), /Users/davec/.pyenv/versions/3.13.2/bin/python3.13 is 33816 bytes
- /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3 is a 10-byte symlink -> python3.14, sha256: e10c4aa36d1774fb13d1a00a99354f844322199243be54f0b050d221d1d887d8
- /Users/davec/.hermes/hermes-agent/venv/bin/python3 sha256: 76ed2ae70cfa9d5896c77747a8b6eafd9250f60dac17a0e0fc18124beae22a70
- /Users/davec/hermes-webui/.venv/bin/python3 sha256: 32d07eca21b7e61ba76a7a866f4289d2962e7ba8f67796d4133a5482fab5279d
- strings in venv python show no hermes or 3.14.7 references (clean stock interpreter)
- Exit code 0, no errors

## Concepts
- Python interpreter sha256 comparison
- venv symlink vs real binary
- hermes tools python-3.14.7
- pyenv 3.13.2

## Files
- `/Users/davec/.venv/bin/python`
- `/Users/davec/.pyenv/versions/3.13.2/bin/python3.13`
- `/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python3`
- `/Users/davec/hermes-webui/.venv/bin/python3`

_Importance: 5 · Confidence: 1_
