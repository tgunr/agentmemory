---
type: file_edit
title: Add podman dataset exclusion to syncoid dpool config
description: Patch on /private/tmp/syncoid.conf-local adding option_exclude_datasets under [dpool]
resource: agentmemory://observation/obs_mvdprc8j_9a12d21785b9
tags: ["syncoid", "ZFS dataset exclusion", "option_exclude_datasets", "configuration file editing", "file_edit"]
timestamp: 2026-10-18T10:59:48.785226+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

A patch added an exclusion pattern for podman datasets under the dpool dataset to a syncoid configuration, preventing those datasets from being synced. This refines backup scope for the syncoid setup and should be preserved in future edits to that config file.

## Facts
- Added option_exclude_datasets = "dpool/podman/.*" to the [dpool] section of /private/tmp/syncoid.conf-local
- Existing dpool settings retained: destination_1 = tank/dpool, use_template = daily, option_recursive = true, option_skip_parent = true
- Patch reported success; lint skipped because no linter exists for .conf-local files
- File had previously been read with offset/limit pagination (partial view), so a full overwrite would be unsafe

## Concepts
- syncoid
- ZFS dataset exclusion
- option_exclude_datasets
- configuration file editing

## Files
- `/private/tmp/syncoid.conf-local`

_Importance: 5 · Confidence: 1_
