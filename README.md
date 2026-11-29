# claude-automation

Shared GitHub Actions for an agentic development flow built on
[`anthropics/claude-code-action`](https://github.com/anthropics/claude-code-action).
Each project repo keeps only thin caller workflows (`examples/`); the logic, scripts and
prompts live here.

| Reusable workflow | Caller (keep the name) | What it does |
|---|---|---|
| `worker.yml` | `claude.yml` | Issue labeled `claude` → builds it on `claude/issue-<n>-<slug>` and opens a PR. On a PR (Claude mention, "Request changes" on a `claude/*` PR, or `claude-fix` label) → pushes fixes to the same branch (optional `fix_model` input: a stronger model for fix rounds). |
| `review.yml` | `claude-review.yml` | Reviews every non-draft PR after CI; posts one sticky **Bottom line** (✅ / ⚠️ / ❌) and a `review:*` label. Starts bounded auto-fix rounds on `claude/*` PRs (`max_fix_rounds`); a ready PR with minor findings gets one polish round unless `auto_fix_minor: false`. |
| `plan.yml` | `claude-plan.yml` | Issue labeled `claude-epic` → proposes ordered, PR-sized sub-issues; `/approve` creates them. `claude-epic-auto` skips the approval. |
| `dispatch.yml` | `claude-dispatch.yml` | When a sub-issue closes, labels the next ready ones `claude` (capped in parallel); closes the epic when all are done. |
| `resume.yml` | `claude-resume.yml` | When Claude asked a question (`claude-needs-input` / `claude-plan-proposed`), your reply re-runs the right flow. |
| `unpause.yml` | `claude-unpause.yml` | Runs paused by the Claude usage limit resume automatically after the reset. |
| `monitor.yml` | `monitor.yml` | Live-site monitor (every 6h, after each deploy, manual): health check + App Insights KQL sweep with no LLM; Claude investigates only new anomalies and files `monitoring` issues. Never auto-fixes. |
| `deps-cache.yml` | `claude-deps-cache.yml` | Optional, with the worker's `deps_cache_paths`: fills the installed-dependencies cache on the default branch (push to a key file, daily, manual). Needed because worker runs started by an issue or comment can restore a cache but not save one. Pass the same setup inputs as `claude.yml`. |

A worker run whose Claude step uses up its time budget (`timeout_minutes`, minus a few minutes kept for
the follow-up steps) is not lost: its progress is saved the same way as a usage-limit pause and the run
resumes immediately, at most twice (`MAX_TIMEOUT_RESUMES`). After that the issue gets `claude-failed`.

Safety nets: `claude-hold` stops anything; agents never push to the default branch, edit
`.github/workflows/`, or commit secrets; reviews never run on fork PRs.

## Setting up a repo
1. Copy the callers you want from `examples/` to `.github/workflows/` and adjust the marked
   lines (CI workflow names and paths for the review; Node and install command for the worker).
   Keep the file names: scripts re-trigger `claude-review.yml` by name.
2. Install the [Claude GitHub App](https://github.com/apps/claude) on the repo.
3. Secrets (Settings → Secrets and variables → Actions):
   - `CLAUDE_CODE_OAUTH_TOKEN`: from `claude setup-token`.
   - `AUTOMATION_PAT`: a fine-grained token for the repo's owner with read/write on Contents,
     Issues, Pull requests, Actions and Variables. Labels and comments made with the job token
     don't trigger other workflows, so the automation uses this token where it has to start
     another run. Required for the planner, dispatcher, resume, unpause and auto-fix.
   Set secrets in the web UI; `gh secret set` without a terminal stores an empty value.
4. Labels: `REPO=owner/name bash scripts/setup-labels.sh`
5. Project knowledge stays in the repo:
   - `CLAUDE.md`: architecture, rules, and the verification commands every agent must run.
   - `.github/claude/checks.sh` (optional): extra deterministic reviewer flags, sourced by
     `scripts/pr-facts.sh`; call `flag MAJOR "text"` using `$files`, `$added_lines`, `$range`.
   - `.github/claude/review-extra.md` (optional): extra review rules.
   - `.github/claude/plan-extra.md` (optional): extra planning rules (e.g. which paths must
     be serialized, design-guide requirements).
   The reviewer reads `checks.sh` and `review-extra.md` from the PR's base branch, so a PR
   can't change what it's judged by.

## Live-site monitor setup
Copy `examples/monitor.yml`. Until the secret and `APPINSIGHTS_APP_ID` exist, it only logs a notice.
1. Create a read-only service principal scoped to the App Insights resource only:
   ```bash
   az ad sp create-for-rbac --name <app>-monitor-reader --role "Monitoring Reader" \
     --scopes <app-insights-resource-id> --json-auth --subscription <id>
   ```
   Its JSON goes in secret `AZURE_MONITOR_CREDENTIALS`. Because it has no subscription-level
   role, the workflow logs in with `allow-no-subscriptions: true`.
2. Repo variables: `APPINSIGHTS_APP_ID` (`az monitor app-insights component show ... --query appId`),
   `API_BASE_URL`, `HEALTH_PATH` (default `/health`), `FRONTEND_URL`.
3. Labels `monitoring` and `monitoring-suppressed` (created by `setup-labels.sh` or by hand).
4. Optional project files:
   - `.github/claude/investigate-extra.md`: what the app is, its Azure resources, and the
     customDimensions worth breaking down by. Appended to `prompts/investigate.md`.
   - `.github/claude/monitor-queries/*.kql` (`queries_dir` input): extra queries. A file with
     the same name as one in `monitor-queries/` replaces it (e.g. to exclude long-lived SSE
     requests from `slow-requests.kql`). Queries use `{{LOOKBACK}}` and must return a `key` column.

How it dedupes: each anomaly's fingerprint (`sha1(query|key)`) is stored as a marker in an
open `monitoring` issue. Tracked anomalies get a "still occurring" comment at most every 20h.
Noise goes into one **"Monitoring: suppressed signals"** issue with a dated marker; a
suppression **expires after 14 days** (undated markers count as expired), so a later
regression on a once-noisy signal is investigated again. Close that issue to un-suppress
everything.
A one-off that has already recovered, typically a cold start right after a deploy swap, is
classified **transient**. It is not filed and not suppressed, only listed in the run summary,
so if it is still firing on the next run it is investigated again.

Fixed issues don't come back as false alarms. When a `monitoring` issue is closed (normally by a
merged `Closes #n` PR), its fingerprints keep being checked for 7 days:
- **Last seen before the fix went live:** the anomaly is a leftover and is skipped. "Went live"
  means the first successful push deploy, after the close, of each workflow in `deploy_workflows`.
- **Seen after the fix went live:** a new issue is filed that names the closed one as a regression.

While that deploy is still running, the fix isn't live yet, so the anomaly is skipped too. Without
`deploy_workflows`, the close time is used. Queries should return a `lastSeen` column for this;
rows without one, like the synthetic checks, are always treated as current.

## Versioning
Callers pin a tag (`@v1`) and each workflow loads its scripts from the same tag
(`automation_ref`, default `v1`). Changes land on `main`; move the tag when they're ready.
