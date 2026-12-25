# Test evidence

Recorded verification results. **None of this was re-run on 2026-12-26**: it is copied
from earlier records and git history. The repository has no automated test suite; the
checks are `npm run build` (`astro build`) and `npm run check` (`astro check`).

| Date | Commit | Command | Result |
| --- | --- | --- | --- |
| 2026-09-11 | foundation (before merge into `main`) | `npm install` | 0 vulnerabilities at the time |
| 2026-09-11 | foundation | `npm run build` | 15 pages, no errors |
| 2026-09-11 | foundation | `npm run check` | 0 errors, 0 warnings, 0 hints |
| 2026-09-11 | foundation | Headless browser at 320, 375, 768, 1024, 1440px | No horizontal overflow, no console errors |
| 2026-12-26 | bb7f75c (PR #2 branch, not on `main`) | `npm run build` | 71 pages |
| 2026-12-26 | bb7f75c | `npm run check` | 0 errors |
| 2026-12-26 | bb7f75c | `dist/` compared with the build before the lockfile refresh | Identical apart from the version tag |
| 2026-12-26 | bb7f75c | Cloudflare preview build for PR #2 | Passes |

## Not run, and why

- No build or check has been recorded for `main` at 5db21f9 since the R&D, resume and
  course work; the PR #2 results above are the nearest evidence (same content, refreshed
  lockfile).
- Responsive and console checks have not been repeated since 2026-09-11, so `/rnd`,
  `/resume` and `/course` have never been browser-checked on record.
- The 2026-12-26 documentation update ran no build or test: it changed docs only, and the
  machine is shared.
