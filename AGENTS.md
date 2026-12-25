# deV633 - agent instructions

deV633 is a personal developer site and engineering knowledge hub: a static Astro 7 site
(TypeScript, Markdown/MDX content collections validated with Zod) built to `dist/` and
served by Cloudflare. No backend, database or CMS. See `README.md` and `docs/CONTEXT.md`.

This repository is **public**. Commit only generic, publishable content.

## Project rules

- Commits and pull requests carry no AI attribution: no `Co-Authored-By` AI trailer, no
  session link, no "Generated with" footer. The commit history belongs to the owner.
  (Owner instruction, 2026-09-11.)
- `main` is protected: work on a branch and open a pull request.
- The brand is written `deV633`. The design comes from `specs/`; read
  `docs/design-reference.md` before changing the look.
- Before finishing, run `npm run build` and `npm run check`.

<!-- agent-governance:begin v1 2026-12-25 -->
## Agent rules (every AI agent: Claude, Codex, Junie, others)

Owner-approved portfolio standard, 2026-12-25. It applies to every session. Repository documents are the source of truth; chat history and per-machine memory are not.

1. **Read first.** Read this file, then `docs/CONTEXT.md` (the index), `docs/ENGINEERING-STATUS.md` and `docs/HANDOVER.md`. After that, read only the specs the task needs.
2. **Check state.** Run `git status`, `git branch --show-current`, `git worktree list` and `git fetch` before you change anything. Uncommitted changes you did not make belong to someone else, so never stash, reset, revert or commit them.
3. **Isolate concurrent work.** If the checkout is dirty, on another task's branch, or in use by another agent, work in your own worktree: `git worktree add ../worktrees/<task> -b <branch> origin/<default>`. Use one task per branch.
4. **Respect decisions.** `docs/DECISIONS.md` and `docs/BUSINESS-RULES.md` bind you. To change one, add a new dated entry with the owner's approval. Never diverge silently.
5. **Show evidence.** Run the tests that cover your change and report the command and its result. Do not claim "done" without evidence. Say what you did not verify.
6. **Leave context behind.** Before you finish:
   - Update `docs/ENGINEERING-STATUS.md`: what changed, branch and commit, tests, next step, blockers.
   - Update `docs/HANDOVER.md`.
   - Record new decisions in `docs/DECISIONS.md`.
   - Put durable facts in `docs/agent-memory/` and list them in its `MEMORY.md`. Never put them in `~/.claude` or `~/.codex`.
7. **Never act without the owner's explicit authorization in this session:** deploy; restart services, servers or apps; change production data or configuration; rotate credentials; force-push or rewrite history; delete branches or worktrees; merge to the default branch.
8. **Confidentiality.** Never commit secrets, tokens, passwords, credentialed connection strings, customer or employee records, personal data, or transcripts. Private repositories follow the same rule. Credentials live in gitignored `.env` files or the owner's vault; documents name the variable, never the value.
<!-- agent-governance:end -->
