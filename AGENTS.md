# IP Security Analyzer — Agent Guidelines

<!-- yoked:shared:commit-signing:begin -->
## Git Commit Signing

- Sign every Git commit with a GitHub-verified key for the committer email. Keep signing enabled; if signing fails, fix the signing setup instead of creating an unsigned commit.
<!-- yoked:shared:commit-signing:end -->

## Repo Rules

<!-- yoked:shared:repo-rules:begin -->
AI review: `NEUTRAL` = merge-allowed (incl outages; retry when practical). Missing/skipped/cancelled ≠ `NEUTRAL`.
Tiers (PR `Notes`; rules=Standard): **Trivial** (docs/config/copy/single-file, no behavior/contract/data/auth/migration impact; agent-instruction surfaces never Trivial): open **draft**, touched-file checks, mark Ready (auto-reviews + arms auto-merge), record state, stop. **Standard**: default behavior change, affected checks. **High-risk**: auth/permissions/PII/migrations/API contracts/concurrency/shared state; full suite + boundary evidence.

PR/merge:

- `.worktrees/` branches only; never push `main`, `--no-verify`, `LEFTHOOK=0`, `LEFTHOOK_EXCLUDE`, or `git reset --hard`; force-push non-default only.
- Run tier checks before push—batch in one command (eg `pnpm typecheck && pnpm exec biome check <files>`) once before commit/PR (pre-commit runs staged Biome). Fix small blockers; else check `origin/main`, report, tag `base-red inherited`.
- Self-review `git diff main...HEAD` before pushing: (1) every `await`/`try`/`catch` logs or propagates errors and preserves cleanup/telemetry in `finally`; (2) validate null/empty/integer/unicode (`Array.from` vs `.slice`), `\s+` splits, and `path.relative` bounds; (3) grep sibling callers, comments, and `README.md` for partial refactors; (4) never loosen test assertions (`toBeGreaterThanOrEqual`, wider regex) or test helpers instead of the wired path; (5) verify workflow/shell/Terraform safety (`persist-credentials: false`, `push`/`workflow_dispatch` parity, temp cleanup, `prevent_destroy`/IAM).
- Linear issue required (except `AGENTS.md`, docs, typo/config, repo addendum). Title: `<LINEAR-ID>: <imperative>` (or `<artifact>: ...`, no Conventional Commits). Body: `Linear`, `What Changed`, `Why`, `Validation`, `Notes`. Base: `main`.
- Standard/High-risk: open **draft**, tier checks, mark Ready once validation passes (auto-triggers `AI Code Review` on ready/push; only comment `/review` on drafts or `/review force` to retry), address review findings, ensure `gh pr merge --auto --squash --delete-branch` (no `auto-merge` label).
- Wait for CI + internal `AI Code Review` (don't wait on external AI; assess if posted). Human approval optional; `CHANGES_REQUESTED` blocks—fix or park draft + blocker/question.
- Reply (`fixed`/`addressed` + `✔`, or `false positive`/`not applicable`/`by design`/`won't fix` + `✖`) before resolving threads. See `yoked-pr-workflow` (Fix PR, etiquette, stuck PRs, `.agents/state/<topic>/current.md`).
- Never merge failing/pending required checks or admin bypass. Author owns merge; done on `MERGED` (or armed on green for Trivial).
- Agent-instruction surfaces (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `skills/**/SKILL.md`, `.agents/**` except `.agents/state/`) need explicit user approval cited in PR body before merge.
- Sweep `gh pr list --author @me --state open` + `.agents/state/*/current.md` at start; never leave unresolved owned PR.
- Linear: follow `linear-cli` org rules; mark `Done` after merge.
- Deploy only on runtime change; verify staging; no prod deploy without explicit user request (unless addendum authorizes).
- Docs: verified behavior only. Subagents don't inherit this—restate git/hook/`.worktrees/` rules in every git-touching prompt.
<!-- yoked:shared:repo-rules:end -->

- Keep `Worker.js` readable and do not add credentials, API tokens, or user IP data to the repository.
- Use the Cloudflare dashboard or Terraform-owned infrastructure only when the user explicitly asks for a deployment or configuration change. This restriction overrides the shared deploy rule above.

## Stack

Single-file Cloudflare Worker (`Worker.js`), no build system, no dependencies, no test suite. `README.md` is the behavioral specification.

## Commands

```bash
node --check Worker.js   # syntax check — the only local gate
```

Deployment is manual through the Cloudflare dashboard on explicit user request only.
