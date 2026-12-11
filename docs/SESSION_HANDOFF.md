# Library Session Handoff

Updated: 2026-12-11T20:10:00+07:00

## Published state

- Project: The Knowledge Shelf at `https://hermes2545.github.io/`.
- Published Reading content commit: `d4cde3f4e133552b998989451d449c652f4e3d02`.
- Public `origin/main` and private `backup/main` matched that commit after the approved publication.
- GitHub Pages run `48784466205` completed successfully.
- Production has 48 Reading entries with **สำรอง OpenBot ด้วย Duplicati** first.
- Public guide URL: `https://hermes2545.github.io/OPENBOT-DUPLICATI-GDRIVE-PUBLIC-GUIDE.html`.

## Published Reading addition

- Title: **คู่มือสำรองและกู้คืน OpenBot ด้วย Duplicati + Google Drive**.
- ID: `openbot-duplicati-gdrive-public-guide`.
- Owner-supplied HTML is preserved byte-for-byte at `OPENBOT-DUPLICATI-GDRIVE-PUBLIC-GUIDE.html`: 70,698 bytes, SHA-256 `4d70666ea65cf5e9201906e5359c7a7ca1b289cacc4eda20d12d6ecdf31b573f`.
- Owner-supplied 1024×1536 RGB PNG cover was resized without cropping to a 600×900 lossless RGB WebP with no EXIF/ICC at `assets/covers/custom/openbot-duplicati-gdrive-public-guide.webp`: 505,064 bytes, SHA-256 `df9b21b63501e918d6b31faa7d31a3ad7e67819da93b5487fc5ae105a1acaa84`.
- Catalog category: `Disaster Recovery`; published timestamp: `2026-12-11T19:22:18+07:00`.
- Work was isolated from the dirty primary NUC and Dell working trees in profile-local scratch workspaces.

## Verification completed

- TDD RED failed first on the missing catalog entry, then passed after implementation.
- Full suite: 196 tests passed.
- Generator drift checks passed: Reading 48, Audio 61, Apps 9, Gallery 8.
- `git diff --check` and staged pre-share scan passed.
- All nine public reference links returned readable pages.
- Real local Chrome desktop and 390px mobile checks confirmed the first shelf card, exact open/download target, 600×900 cover, 16-chapter guide, chapter selector, theme/font controls, keyboard focus, no relevant browser/network errors, and zero horizontal overflow.

## Publication verification

- The scoped commit was transferred to the verified Dell host without modifying its dirty primary tree, then fast-forward pushed to both remotes; no force push or history rewrite was used.
- Cache-busted Production SHA-256 matched Local for `index.html`, `data/books.json`, the owner HTML, and the cover.
- Live desktop and 390px mobile Chrome checks confirmed 48 cards with the new guide first, working chapter selection and theme/font controls, no relevant browser/network errors, zero horizontal overflow, and no visible layout defects.
- The first Production browser run observed one transient HTTP 503 for an unrelated older GrokRouter cover; a clean rerun had no warnings or failures.
- This documentation close-out is the only follow-up change after the content commit.
- Do not reset, clean, stash, merge, or overwrite the original NUC or Dell working trees; both contain unrelated pre-existing changes.
