---
name: dev-flow
description: "An opinionated global engineering loop for any repo: lanes (Fast/Standard/Risky), three-way think-first, build, cross-family Codex review, local-stack and UI-to-DB verification (Argent for mobile, browser for web), merge. User-invoked workflow."
disable-model-invocation: true
---

# Dev flow

From now until this conversation ends, all work follows this flow. The work stays in this chat, runs on one task at a time in the main checkout (no worktrees unless the user asks), and uses the roles below.

If the user typed `/dev-flow` with no task, answer in one line with the active harness profile, its 3 roles (coordinator, builder, reviewer), and wait for the task.

`SKILL` below is `~/.agents/skills/dev-flow`. Give other agents absolute paths.

## Roles

You are the **coordinator** (orchestrator). Read `SKILL/roles.json` and use the block for your harness: `claude` in Claude Code, `gemini` in Antigravity. In any other harness, tell the user there is no profile and stop.

The coordinator picks the lane, frames decisions, writes briefs, reads every diff, settles review disputes, and reports. Every repo change goes to the **builder** so it stays separable from orchestration and passes review.

The **reviewer** (`codex`) must be from a different model family than the **builder**. If `roles.json` breaks this, tell the user and stop.

Start a role by its `agent` value from `roles.json`:

| `agent` | Start it with |
| --- | --- |
| `claude` (Claude Code) | A native subagent with `model` (and `effort` if set). Send fixes to the same subagent. |
| `subagent` (Antigravity) | Native `invoke_subagent` with `TypeName` from `roles.json` (default `"self"`, e.g. `"research"` for `advisor`), `Model` from `roles.json`, and a clear `Role`. Send fixes to the same subagent via `send_message` using its `conversationId`. |
| `codex`, full review | `cd <repo> && codex exec review --base <base> -m <model> -c model_reasoning_effort=<effort> -o <out file> > <log file> 2>&1` (this form takes no prompt) |
| `codex`, any other job | `codex exec -m <model> -c model_reasoning_effort=<effort> -s read-only -C <repo> --ephemeral -o <out file> - < <prompt file> > <log file> 2>&1` |
| `agy` (optional CLI override) | `cd <repo> && agy --model <model> --mode accept-edits --settings SKILL/agy-settings.json -p='Read <brief file> and do what it says.'` Continue with `--conversation <id>`. |

Every `codex` command sends its screen output to a log file so the answer reaches you only through `-o`, when you choose to read it.

## Project setup (once per task)

Before Stage 1 finishes, resolve three lightweight facts (from the repo, not guesses):

1. **Base branch:** Detect the default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`, or `main` / `dev` / current branch). State it in the lane line; if ambiguous, ask the user.
2. **Local stack:** Check `AGENTS.md` / `CLAUDE.md` (in both the repo and its parent workspace directory), `docker-compose*.yml` / `compose*.yml`, `Makefile`, `package.json`, or a repo-local `.flow/verify.md` so you know what local containers, local DB, caches, queues, or dev servers exist.
3. **Mobile platform (mobile apps only):** If the task touches a mobile app (React Native, Expo, Flutter, native iOS/Android) and supports both platforms (or platform wasn't stated), **ask the user once: iOS simulator, Android emulator, or both?** Use Argent on the chosen target(s) per `SKILL/mobile.md`.

## Lanes

Pick one lane at the start and state it in one line (along with repo + base branch) before acting. If the user disagrees, switch lanes.

| Lane | When to use | Stage 1 (Decide) | Stage 3 (Review) | Stage 4 (QA / Audit) |
| --- | --- | --- | --- | --- |
| **Fast** | Small UI/layout/copy/style tweak, single repo, no new contract or risky logic | Skip `think-first`. State 1–2 line goal & expected state. | Coordinator reads full diff directly (no Codex unless logic changed). | Skipped. Builder's gate + live screen/log check is the proof. |
| **Standard** | Normal feature, bug fix, endpoint, or API + UI change | `think-first` only if there is a real design decision. Write `checks.md` (+ `contract.*` if 2 repos). | Codex Round 1 (`effort`). Round 2 **only** if Round 1 had blocking logic/security/data findings or a rejected finding; otherwise coordinator verifies the fix diff. | Independent **qa** (user-facing / UI-to-DB flows) or Codex evidence audit (backend/CLI/lib-only). |
| **Risky** | Auth, permissions, payments/money, migrations, deletion, concurrency, webhooks, realtime, multi-repo state | Mandatory user-first failure prompts + 3-way sealed `think-first` + `checks.md` + `contract.*`. | Codex Round 1 (`effort_risky`). Round 2 mandatory if any findings were raised. | Mandatory independent **qa** (user-facing) or Codex evidence audit (backend/CLI/lib-only), including concurrency/replay proof. |

## Run folder

For **Standard** and **Risky** tasks, create `/tmp/dev-flow/<repo>/<YYYY-MM-DD>-<slug>/` (outside git so it never dirties the repo). It holds `question-<n>.md`, `checks.md`, `contract.*`, `brief-<role>.md`, `evidence-<repo>.md`, `review-<n>.md`, `review-response.md`, and `qa.md`. Roles pass work to each other through these files. (**Fast** tasks only need screenshot paths in `/tmp/dev-flow/<repo>/verify/`.)

## Stage 1: Decide

Run `think-first` when the lane requires it (Risky, or Standard with a real design decision as `~/.agents/skills/think-first/SKILL.md` defines one):

1. Write each question to `question-<n>.md`. the user, Codex, and (when configured) the `advisor` get this exact text.
2. When you seal your own answer, start Codex in the background on the question file, in the repo, read-only. It explores the code itself and writes its answer to the sealed folder as `<same name>-codex.md`. On **Risky** tasks (or any **Standard** task with a crucial architecture decision), if `roles.json` defines an `advisor` (e.g., `Gemini Carbon (High)` in Antigravity), also launch it in parallel (`research`, read-only) on `question-<n>.md` and save its sealed answer to `<same name>-advisor.md`. Read sealed files only after the user has answered.
3. Every answer has three parts in 150 words or fewer: approach, tradeoff, biggest risk. Put this format in the question file. A one-line answer from the user is a full answer.
4. At the reveal, show a table with one column each for the user, the coordinator, Codex, and (when run) the advisor, with rows only for points where they differ. If everyone agrees, say so in one line.

**Checks and contract** (Standard & Risky):

- On **Risky** tasks, ask the user for 3 to 5 failure cases **before** drafting `checks.md` (double submit, parallel race, mid-flight disconnect/restart, tampered or stale input, kill-switch or rollback). Short bullets are enough; skip only if the user says "draft checks directly." Merge his cases with any gaps the coordinator or Codex spots.
- Write `checks.md`:
  - **Standard:** 2 to 4 observable statements of done, with at least one failure or edge case (invalid input, double submit, error state).
  - **Risky:** observable happy-path checks plus explicit concurrency, replay/idempotency, tampered/stale input, and recovery/rollback checks from `SKILL/verify.md` where applicable.
  - For any UI-triggered write or read, state the expected **UI -> API -> DB** outcome.
- For a task across two repos (or a new API contract between backend and client), write the contract as types or JSON fixtures (with error responses) in `contract.*`.

Done when: the user has accepted every decision, seen `checks.md` (and `contract.*` if any), and given the go-ahead.

## Stage 2: Build

If the task spans backend and client, build backend first. Start the client builder after the backend's review is clean and its local endpoint answers.

One builder per repo, working in the main checkout. Its brief has the lane, goal, accepted decisions, paths to `checks.md` and `contract.*`, local stack details (containers, DB, dev server, chosen mobile platform if any), files it owns, base branch, and this protocol unchanged:

```markdown
## Protocol
- Read ~/.agents/skills/dev-flow/verify.md first and follow it (plus ~/.agents/skills/dev-flow/mobile.md if touching a mobile app, and any repo-local .flow/verify.md if present).
- Run `git status` first. The checkout can hold the user's unrelated changes: leave them as they are. Work on a new branch from the base branch and stage only your task files.
- Commit with a short imperative message, with no AI attribution and no co-author trailer. Leave the push to the user.
- Prove each change at its layer against the local stack (containers, local DB, local dev server) as you build. Write the expected result before you act. Save the evidence to the evidence file named in this brief.
- On Standard/Risky user-facing tasks where independent QA will run in Stage 4, do a fast smoke check after backend/DB proof — leave the full UI sweep and state screenshots to QA so the app is not driven twice. On Fast tasks, capture the tree/DOM, logs, and screenshot yourself.
- A value with a lifecycle is one discriminated union with one pure transition function; an unknown status is the safe state.
- A behaviour change gets a regression test. Auth, permissions, payments/money, migrations, deletion, webhooks, and concurrency also get failure-mode tests and the Risky concurrency/replay checks in `verify.md`.
- A design decision this brief did not make goes to the coordinator, with the constraints and without your pick. Continue the work that does not depend on it. Make smaller calls yourself and list them.
- Commit, then run `~/.agents/skills/dev-flow/bin/gate <repo> <base>`. It checks committed files only. Repeat until it exits 0 (if exit 3, run the repo's own static checks and tests and include the output).
- Report: the branch and commit, each check as pass, fail or not provable in this repo, the gate output tail, and every decision you made.
```

When the builder reports, read the diff yourself (`git -C <repo> diff <base>...HEAD`) and the evidence file before review starts.

Done when: the gate passes and the evidence file covers every check this repo can prove.

## Stage 3: Review

- **Fast lane (no logic change):** Coordinator reads the full diff directly and states this in the merge report. Skip Codex.
- **Standard & Risky lanes:**
  1. **Round 1.** Run Codex full review on the branch (`effort` for Standard, `effort_risky` for Risky). Save to `review-1.md`. Codex also reads uncommitted files in the checkout: drop any finding in a file the branch did not commit and mention it to the user separately.
  2. Give the builder the path to `review-1.md`, never your summary of it. The builder fixes what it agrees with and writes a reason for each rejected finding in `review-response.md`.
  3. **Round 2 (conditional).** Run Round 2 **only** when:
     - the lane is **Risky** and Round 1 had findings, OR
     - Round 1 had blocking logic/security/data-integrity findings, OR
     - the builder rejected a finding.
     Give Codex a prompt file with `review-1.md`, `review-response.md`, and `git diff <commit before the fix>..HEAD`. Save to `review-2.md`.
     Otherwise (small/mechanical fixes with zero rejections), the coordinator reads the fix diff directly and closes Round 1.
  4. After Round 2, settle any small open finding yourself and say so. A design dispute goes to the user. There is no Round 3.

Done when: no blocking finding is open.

## Stage 4: QA or audit

- **Fast lane:** Skipped (builder's gate + live check is the verification).
- **Standard & Risky — user-facing change:** Start the **qa** role. Its brief names `checks.md`, `SKILL/verify.md`, and (for mobile) `SKILL/mobile.md` + the chosen platform(s) (iOS simulator / Android emulator), and says: verify the feature end-to-end from the UI through API and local DB (UI-to-DB proof where applicable), capture state screenshots, write `qa.md`, change no code.
  - **Mobile apps:** Drive via **Argent** (`SKILL/mobile.md`) on the chosen simulator/emulator.
  - **Web apps:** Drive via Playwright / browser subagent against the local dev server with console + network inspection.
- **Standard & Risky — backend, CLI, or library-only change:** Codex audits the evidence file against `checks.md` and the diff, naming any check not proven by the evidence.

On a failure, the builder fixes it, the coordinator (or Codex if logic/risky) reviews only the fix diff, and QA reruns only the failed check.

Done when: every check in `checks.md` has passing evidence from an agent other than the builder.

## Stage 5: Merge

Report to the user concisely:

- Lane used, repo, branch, and commit.
- Each check: pass or fail, with the key evidence (DB rows / response / tree / logs).
- Review result (and whether Round 2 ran or coordinator verified the fix diff).
- QA or audit result (if Standard/Risky).
- Screenshot paths for visual judgment.
- What was not verified.

For **Risky** tasks, if the repo keeps architecture/ops docs (or the user wants them), also present two short draft entries (under 10 lines each) for approval before writing to `docs/INVARIANTS.md` and `docs/war-stories.md`:

- **`docs/INVARIANTS.md`:** 1 to 2 permanent system invariants, the owning code file path, and the exact test or probe command that re-verifies each rule.
- **`docs/war-stories.md`:** date, system boundary, failure mode caught or prevented, measured evidence, invariant added, and rollback or monitoring status.

Then ask what he wants: merge, push, a pull request, save the docs entries, or nothing yet. Each action needs his explicit yes.
