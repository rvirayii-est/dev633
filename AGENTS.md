# deV633 - agent instructions

deV633 is a personal developer site and engineering knowledge hub: a static Astro 7 site
(TypeScript, Markdown/MDX content collections validated with Zod) built to `dist/` and
served by Cloudflare. No backend, database or CMS. See `README.md` and `docs/CONTEXT.md`.

This repository is **public**. Commit only generic, publishable content.

## Project rules

- Commits and pull requests carry no AI attribution: no `Co-Authored-By` AI trailer, no
  session link, no "Generated with" footer. The commit history belongs to the owner.
  (Owner instruction, 2026-09-11.)
- `main` is protected (force-push and deletion blocked). Site and dependency changes go
  through a pull request that the owner merges. **Any push or merge to `main` triggers a
  Cloudflare build of the live site**, so it needs the owner's authorization.
- PR #2 (`p5/deps-security-2026-12-25`) is open and waits for the owner. Do not merge,
  rebase or close it, and do not touch its worktree.
- Never edit `src/content/course/` by hand; regenerate it with `npm run sync:course`.
- Public-content rules: no secrets or details of any security finding, no internal IP
  addresses or hostnames, no backup locations, no `docs/agent-memory/`, no personal data
  beyond what the site already publishes.
- The brand is written `deV633`. The design comes from `specs/`; read
  `docs/design-reference.md` before changing the look.
- Before finishing, run `npm run build` and `npm run check`.

<!-- agent-governance:begin v1 2026-12-25 -->
## Agent rules (every AI agent: Claude, Codex, Junie, others)

Owner-approved portfolio standard, 2026-12-25. It applies to every session. Repository documents are the source of truth; chat history and per-machine memory are not.

1. **Read first.** Read this file, then `docs/CONTEXT.md` (the index), `docs/project-context/current-state.md` (engineering status) and `docs/project-context/next-steps.md` (handover). After that, read only the specs the task needs.
2. **Check state.** Run `git status`, `git branch --show-current`, `git worktree list` and `git fetch` before you change anything. Uncommitted changes you did not make belong to someone else, so never stash, reset, revert or commit them.
3. **Isolate concurrent work.** If the checkout is dirty, on another task's branch, or in use by another agent, work in your own worktree: `git worktree add ../worktrees/<task> -b <branch> origin/<default>`. Use one task per branch.
4. **Respect decisions.** `docs/project-context/decisions.md` and the content rules in `docs/content-guide.md` and `docs/design-reference.md` bind you. To change one, add a new dated entry with the owner's approval. Never diverge silently.
5. **Show evidence.** Run the tests that cover your change and report the command and its result. Do not claim "done" without evidence. Say what you did not verify.
6. **Leave context behind.** Before you finish:
   - Update `docs/project-context/current-state.md`: what changed, branch and commit, next step, blockers.
   - Record build and check results in `docs/TEST-EVIDENCE.md`.
   - Update `docs/project-context/next-steps.md`.
   - Record new decisions and pending owner approvals in `docs/project-context/decisions.md`.
   - This repository is public: there is no `docs/agent-memory/`. Durable facts go in the files above if publishable, and never in `~/.claude` or `~/.codex`.
7. **Never act without the owner's explicit authorization in this session:** deploy; restart services, servers or apps; change production data or configuration; rotate credentials; force-push or rewrite history; delete branches or worktrees; merge to the default branch.
8. **Confidentiality.** Never commit secrets, tokens, passwords, credentialed connection strings, customer or employee records, personal data, or transcripts. Private repositories follow the same rule. Credentials live in gitignored `.env` files or the owner's vault; documents name the variable, never the value.
<!-- agent-governance:end -->
