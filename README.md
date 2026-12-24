# house-archive

Emergency copy of the LyfeDesk / TEAR-IT house source tree ("medium" tier of `rezip-house.sh`).

- Archive: `x0.parent-level-dev-env-04.04_20261224-102101_medium_54mb.7z` (7-Zip, 169,955 entries)
- Taken: 2026-12-24 from branch `claude` at commit `18e69cf70`
- Contents: code, scripts, docs and `.pdl` data. Left out by the tier: compiled programs, `.git`, vendored asset packs, art and sound files, logs.
- Restore: `7z x x0.parent-level-dev-env-04.04_20261224-102101_medium_54mb.7z`, then build with `sh '$.crypts/button.sh' build`.
- Verify: `sha256sum -c SHA256SUMS.txt`

History lives in the main repository; this repo only holds snapshots.
