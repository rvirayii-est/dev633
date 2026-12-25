# Context index

Last updated: 2026-12-25. Start here, after `AGENTS.md`.

## Purpose

deV633 is a static personal developer site (Astro 7, TypeScript, Markdown content in Git,
deployed by Cloudflare). Publishing is: write Markdown, commit, push, Cloudflare builds.

## Where to find

| Standard file | In this repository |
| --- | --- |
| Agent rules | `AGENTS.md` (`CLAUDE.md` and `.junie/guidelines.md` point to it) |
| Architecture | `docs/architecture.md` |
| Business / content rules | `docs/content-guide.md`, `docs/design-reference.md`, `docs/design-system.md` |
| Decisions | `docs/project-context/decisions.md` (ADR log) |
| Engineering status | `docs/project-context/current-state.md` (see the staleness note below) |
| Handover / next steps | `docs/project-context/next-steps.md` |
| Environments and deploy | `docs/deployment.md`, `wrangler.jsonc` |
| Orientation | `docs/project-context/README.md`, `README.md` |
| Design reference | `specs/` |
| Agent memory | Not kept in this public repository. |

## Runbooks

- Local: `npm install`, `npm run dev` (port 4321), `npm run build`, `npm run preview`,
  `npm run check`.
- Course sync: `npm run sync:course` (`scripts/sync-course.mjs`).
- Deploy: push to `main` via a merged pull request; Cloudflare builds it. Details in
  `docs/deployment.md`.

## Staleness notes (checked against `origin/main` d6b8dd6, 2026-12-25)

`docs/project-context/current-state.md` and `next-steps.md` were last updated
2026-09-11. Since then, per git history:

- `feat/dev633-foundation` has been merged into `main` (current-state still says "not
  merged").
- Projects was renamed to R&D, a resume page, portrait/avatar, Security Lab entries,
  R&D search, and a Java by Building course section (48 lessons) were added; RSS
  subscribe links were dropped.
- `wrangler.jsonc` (commit 6058689) serves `dist/` as Cloudflare Workers static assets
  for `npx wrangler deploy`, while `docs/deployment.md` still describes a Pages-only
  setup with no Workers. Which Cloudflare product serves the live site is unverified;
  the owner should confirm and update `docs/deployment.md`.
- `SITE.url` in `src/data/site.ts` is still `https://dev633.pages.dev`.
