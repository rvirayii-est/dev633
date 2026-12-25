# Context index

Last updated: 2026-12-26. Start here, after `AGENTS.md`. This repository is
self-contained: everything an agent needs to resume work is in these files.

## Purpose

deV633 is the owner's public personal developer site and engineering knowledge hub, for
readers interested in the systems the owner builds and the notes kept while building
them. Static Astro 7 site (TypeScript strict, Markdown/MDX content collections validated
with Zod, hand-written CSS), no backend, database or CMS. Built to `dist/` and served by
Cloudflare. Publishing is: write Markdown, commit, merge to `main`, Cloudflare builds.

## Current state

Live, built from `main` at 5db21f9. Sections: Learnings, R&D (with the Security Lab
series and search), Resume, About, and the 48-lesson Java by Building course. The
dependency security fix is waiting in open PR #2 for the owner, because merging deploys
the live site. Detail: `docs/project-context/current-state.md`.

## Where to find

| Standard file | In this repository |
| --- | --- |
| Agent rules | `AGENTS.md` (`CLAUDE.md` and `.junie/guidelines.md` point to it) |
| Engineering status (done and outstanding) | `docs/project-context/current-state.md` |
| Test evidence | `docs/TEST-EVIDENCE.md` |
| Decisions and pending owner approvals | `docs/project-context/decisions.md` |
| Handover / next steps | `docs/project-context/next-steps.md` |
| Architecture | `docs/architecture.md` |
| Content and design rules | `docs/content-guide.md`, `docs/design-reference.md`, `docs/design-system.md` |
| Environments and deploy | `docs/deployment.md`, `wrangler.jsonc` |
| Orientation | `docs/project-context/README.md`, `README.md` |
| Design reference | `specs/` |
| Agent memory | Not kept in this public repository. |

## Runbooks

- Node 22 (`.node-version`). No local infrastructure, database or environment variables.
- Local: `npm install`, `npm run dev` (Astro dev server, port 4321), `npm run build`,
  `npm run preview`, `npm run check`. There is no test suite; build and check are the
  verification.
- Course sync: `npm run sync:course` (`scripts/sync-course.mjs`).
- Deploy: a merge to `main` triggers the Cloudflare build of the live site. Owner only.
  Details in `docs/deployment.md`.

## Development history

| Date | Milestone | Commit |
| --- | --- | --- |
| 2026-09-11 | Astro foundation, design from `specs/`, content collections, project pages | fe020cb, a808423, d19fcc3, d697378 |
| 2026-09-11 | Architecture and deployment docs; rebrand to deV633 | 413cc2e, 1f1c68c |
| 2026-09-11 | Node 22 pin; Wrangler config for Workers static assets | 5f3cec4, 6058689 |
| 2026-09-11 | Resume page and career history; Projects renamed to R&D | b59834e, 01b84fe |
| 2026-09-12 | Home avatar, generalized job title | a541162 |
| 2026-09-13 | Security Lab series started in R&D | 14173d5, 2adea09 |
| 2026-09-14 | Security Lab 002; R&D search; RSS subscribe links dropped | 00b7009, 3b9b6cd |
| 2026-11-12 | Java by Building course section, 48 lessons | d80eb50 |
| 2026-11-16 | Course sync script updated | d6b8dd6 |
| 2026-12-25 | Agent governance and project context docs (PR #1); status refresh | 4a5c067, 5db21f9 |
| 2026-12-26 | Dependency lockfile refresh, open as PR #2 (not on `main`) | bb7f75c |
| 2026-12-26 | Self-contained project context and test evidence | this commit |

## Cross-project dependencies

- **java-by-building** (public course repository): source of truth for
  `src/content/course/`. `scripts/sync-course.mjs` reads `lessons/index.json` and each
  lesson README from a local checkout (default `../learning/java-by-building`, or the
  path given as an argument or in `COURSE_REPO`) and writes generated Markdown that is
  committed, so the Cloudflare build never needs the course repository. Lesson changes
  there reach this site only after a re-sync and a merge here.
- **Cloudflare**: hosting and build. No other runtime dependency.

## Open questions

- Which Cloudflare product serves the live site: `wrangler.jsonc` (6058689) configures
  Workers static assets, while `docs/deployment.md` describes Pages only. Owner to
  confirm, then correct `docs/deployment.md`.
- `SITE.url` in `src/data/site.ts` is still `https://dev633.pages.dev`.
