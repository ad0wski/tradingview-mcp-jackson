# 46 — V1 FROZEN REFERENCE & FAZA 0 (V1 PROTECTION) RECORD

FAZA 0 record per `44_V2_IMPLEMENTATION_AND_VALIDATION_PLAN.md`. Establishes the exact, checksummed reference point of V1 before any V2 skeleton work begins, and confirms V1 was not touched during this stage.

## 1. V1 frozen file

- **File:** `strategy-project/03_pine_v1/MNQ_iFVG_Reversal_Strategy_V1.pine`
- **SHA-256 checksum:** `66ac7a0a90939494bf4e68c7b0490bdfa307429d054905cd3c7f9052f5116056`
- **Last commit that modified this file:** `8a3d4dc6e7dbd9d1b33d2d44e4dcb338c951b49e` (2026-07-10 11:19:02 +0200)
- **Repo state at time of this record:** working tree clean except `package-lock.json` (pre-existing, unrelated, never staged) — confirmed via `git status --porcelain` immediately before writing this document.

## 2. Verification performed (this stage)

- `git status --porcelain` — only `package-lock.json` modified; no accidental changes to any tracked file.
- `git diff --stat -- strategy-project/03_pine_v1/MNQ_iFVG_Reversal_Strategy_V1.pine` — **empty**, confirming zero diff on the V1 strategy file itself.
- SHA-256 recomputed on the current working-tree copy of the file and matches the value recorded earlier in this project's working notes (`66ac7a0a90939494bf4e68c7b0490bdfa307429d054905cd3c7f9052f5116056`) — no drift.
- `git log -1 --format="%H %ci" -- strategy-project/03_pine_v1/MNQ_iFVG_Reversal_Strategy_V1.pine` — confirms `8a3d4dc6e7dbd9d1b33d2d44e4dcb338c951b49e` as the last commit touching the file, unchanged since the prior stage.

## 3. Rollback instructions

If any future V2 work is ever suspected of having touched V1 (accidentally or otherwise):

1. Run `git diff --stat -- strategy-project/03_pine_v1/MNQ_iFVG_Reversal_Strategy_V1.pine` against the current working tree — any non-empty output means the file has drifted from this frozen reference.
2. Recompute the SHA-256 checksum of the current file and compare against `66ac7a0a90939494bf4e68c7b0490bdfa307429d054905cd3c7f9052f5116056`. A mismatch confirms unintended modification.
3. To restore the exact frozen version: `git checkout 8a3d4dc6e7dbd9d1b33d2d44e4dcb338c951b49e -- strategy-project/03_pine_v1/MNQ_iFVG_Reversal_Strategy_V1.pine`
4. Re-run the SHA-256 check after restoring to confirm the checksum matches `66ac7a0a90939494bf4e68c7b0490bdfa307429d054905cd3c7f9052f5116056` again before resuming any work.
5. V1 must never be edited, copied-over, or moved as part of any V2 stage — V2 lives exclusively under `strategy-project/03_pine_v2/`, a separate, newly created folder with no shared files.

## 4. V2 isolation confirmation

- `strategy-project/03_pine_v2/` created fresh in this stage — did not exist before.
- No file under `strategy-project/03_pine_v1/` (other than the append-only `IMPLEMENTATION_NOTES_V1.md` log, which is documentation, not strategy code, and carries no trading logic) was modified in this stage or the prior COMMIT A.

## Status

`V1_FROZEN_REFERENCE_RECORDED_SHA256_66AC7A0A_LAST_COMMIT_8A3D4DC6_V2_FOLDER_CREATED_ISOLATED_FAZA_0_COMPLETE`
