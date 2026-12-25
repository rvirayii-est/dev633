# Next steps

Last updated: 2026-12-26. This is the handover file.

Prioritised. Keep it short: if everything is P0, nothing is.

## P0

1. **Owner: merge PR #2** (dependency security fix). Merging deploys the live site.
   After the merge, record the `main` build in `docs/TEST-EVIDENCE.md`.
   Cloudflare already builds `main`; confirm whether it is Pages or Workers static
   assets and fix `docs/deployment.md` to match. Update `SITE.url` and the `Sitemap:`
   line in `public/robots.txt` only if a custom domain is attached.
2. **Decide on a public contact address.** `SITE.email` is empty, so the about page
   hides that row. `/resume` already shows the address in `RESUME.email`
   (`src/data/resume.ts`); confirm it should be public (pending approval in `decisions.md`).
3. **Browser-check the newer pages** (`/rnd`, `/resume`, `/course`) at the widths in
   `docs/TEST-EVIDENCE.md`; they have never been checked on record.

## P1

4. **Write the first real learning entries.** The four starter notes exist to prove
   the pipeline. Aim for entries drawn from actual debugging and design work.
5. **Rewrite the about page copy in your own voice.** The structure is right; the
   sentences are a reasonable draft, not your words.
6. **Add a real Open Graph image.** `public/og-default.svg` is generated. Per-entry
   cards can come later.

## P2

7. **Tag pages.** Categories have routes; tags do not. Worth it once tags are used
   consistently across a dozen or more entries.
8. **Archive pagination.** Add it when the archive passes roughly 30 entries.
9. **Search for learnings.** R&D already has search (3b9b6cd); extend it only if
   category browsing stops being enough.
10. **A third collection for long-form writing** if a piece appears that is genuinely
    not a learning or a project.
