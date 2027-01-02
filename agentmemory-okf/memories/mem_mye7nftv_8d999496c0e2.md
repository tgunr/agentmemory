---
type: Fact
title: # File sessions into projects, create Abacus Archive project, verify end-to-end

description: # File sessions into projects, create Abacus Archive project, verify end-to-end

source: hermes
session_id: local-ff0724d581027a91bde4512a7b2e7ecea9b48785a91199488889dab1f1aabfe4
resource: hermes://se
resource: agentmemory://memory/mem_mye7nftv_8d999496c0e2
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_76a447f4"]
timestamp: 2027-01-02T09:19:42.134Z
source: agentmemory
strength: 7
---
# Content

# File sessions into projects, create Abacus Archive project, verify end-to-end

source: hermes
session_id: local-ff0724d581027a91bde4512a7b2e7ecea9b48785a91199488889dab1f1aabfe4
resource: hermes://session/local-ff0724d581027a91bde4512a7b2e7ecea9b48785a91199488889dab1f1aabfe4

# Conversation

- **Session ID:** `local-ff0724d581027a91bde4512a7b2e7ecea9b48785a91199488889dab1f1aabfe4`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2027-01-01T15:41:04Z
- **Ended:** 2027-01-01T15:55:37Z
- **Messages:** 160
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_76a447f4`
- **Tokens:** 103205 in / 38956 out

---

### 👤 User — 2027-01-01T15:41:36Z

# Kanban task t_76a447f4: File sessions into projects, create Abacus Archive project, verify end-to-end

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_76a447f4

## Body
Goal: apply the classification, create the fallback archive project, and confirm the whole archive is usable.

Steps:
1. Read the classification mapping produced upstream and the normalized archive.
2. Ensure a project named 'Abacus Archive' exists under the default profile; create it if missing.
3. File each session into its assigned project. Sessions marked UNMATCHED — and any low-confidence ones the user has not confirmed — go into 'Abacus Archive' under the default profile. Ask the user about ambiguous cases only if the mapping explicitly flagged them as needing a decision.
4. Confirm the project assignments are reflected in the Hermes search/review surface and that agentmemory entries carry the final project tag.
5. Run an end-to-end check: search for a known phrase from a session and confirm it is findable and shows the correct project; confirm counts per project match the mapping.
6. Write a final report: total sessions archived, breakdown by project, anything left unmatched or needing user attention, and how to search the archive going forward.

Acceptance: 'Abacus Archive' project exists under default, every session is filed somewhere, search returns correct project context, and the final report is written.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_09abcda9 (completed 1h ago)
Classified all 450 archived Abacus sessions against the existing Hermes projects (31 projects in projects.db + 4 profiles, scopes read from the DB/registry). Built a content-based classifier (keyword lexicon scored over title + full user turns + bot text), then hand-read every session it was unsure about (no-hit, weak, or tied) and recorded explicit decisions. Output: mapping.csv / mapping.json (450 rows, one per manifest session), review.csv (90 flagged rows), SUMMARY.md. Result: 286 matched to 18 existing projects, 164 UNMATCHED (fallback Abacus Archive), 53 low-confidence, 47 mixed. Verified: 450/450 manifest ids present exactly once, titles match, confidence values valid, review_flag == low∨mixed, JSON and CSV identical, row numbers contiguous.
_metadata_: `{"artifacts": ["/home/davec/data/abacus-export/classification/mapping.csv", "/home/davec/data/abacus-export/classification/mapping.json", "/home/davec/data/abacus-export/classification/review.csv", "/home/davec/data/abacus-export/classification/SUMMARY.md"], "columns": ["row", "session_id", "title", "date", "message_count", "conv_type", "destination", "destination_profile", "confidence", "mixed", "review_flag", "rationale", "unmatched_topic", "alternative", "evidence_terms", "decided_by"], "counts_per_destination": {"UNMATCHED": 164, "ctc": 11, "designs": 11, "develop": 1, "equipment": 33, "eviction": 4, "hermes": 17, "home": 31, "ideas": 5, "laser": 25, "laseruv": 16, "music": 1, "onefinity": 57, "openwarp": 3, "pro": 1, "products": 36, "software": 27, "systems": 6, "website": 1}, "deliverable_dir": "/home/davec/data/abacus-export/classification", "destinations_with_zero_matches": ["dxf", "imgtagplus", "multiboard", "factor", "p3", "xtool-studio", "hermesagent", "crs-swag", "mikrotik", "mini", "pvedavec", "pveroot", "redline"], "downstream_contract": 
