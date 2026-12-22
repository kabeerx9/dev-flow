# Verify a change

Prove each change at the layer that changed. For every check:

1. Write the **expected** result first: the DB row values, response fields, queue/realtime message, or text on screen.
2. Act.
3. Read the result from the system and compare it to what you wrote.

**Evidence** is something you read from the system: DB rows, a response body, a message, a log line, an element tree / DOM snapshot, a test result. A statement that the code is correct is not evidence. An endpoint that returns 200 can still write wrong data, so a mutation is proven in the local database.

## Local stack (containers, DB, emulators, caches, services)

Most projects run a local stack via Docker Compose, local containers, BaaS emulators (`supabase start`, `firebase emulators:start`), or local dev servers (Postgres/MySQL/SQLite/Mongo, Redis/Valkey, queues, API server, web/mobile dev server).

Before running checks:

1. **Discover what's running:** Inspect `docker ps`, `docker-compose*.yml` / `compose*.yml`, `supabase/`, `firebase.json`, `Makefile`, `package.json`, and `AGENTS.md` / `CLAUDE.md` (or `.flow/verify.md` if present).
2. **Confirm everything is local:** Check the service's connection target (`127.0.0.1`, `localhost`, local container network, local emulator, or local SQLite file). **Never** seed, mutate, or migrate against production or shared staging. If a project has **no local DB or emulator** and only uses a remote dev cloud project (e.g. dev Supabase/Firebase), ask the user before writing test records and clean them up afterward.
3. **Keep secrets out of outputs:** Never print `.env` secrets, tokens, or API keys into logs, evidence files, or reports.
4. **If the local stack is down:** Ask the user to start it (or confirm before running a compose/start command if startup has side effects). Report blocked runtime checks explicitly — never fake a pass.
5. **Clean process for compiled services:** Hot-reloading servers (Django runserver, Next.js, Metro, Vite) pick up edits automatically. For compiled or non-reloading services (Go, Rust, built Node/TS workers, container-baked images), rebuild/restart the service once before capturing final evidence so proof comes from a clean process.

## UI-to-DB proof (end-to-end UI reads & mutations)

Whenever a change triggers a GET or POST/PATCH/DELETE from a mobile or web app, prove the full vertical slice — not just `curl` and not just a screenshot:

1. **DB before:** Query the local database (`docker exec ... psql`, `sqlite3`, `mongosh`, `redis-cli`, etc.) and record the exact before-state (row values / counts).
2. **Trigger from the app:**
   - **Mobile app:** Follow `mobile.md` in this folder. Start Argent network capture (`network-capture-start`), perform the real user action on the chosen simulator/emulator, and inspect the request/response with `view-network-logs` and `view-network-request-details` (status code, request payload, response body).
   - **Web app:** Drive the real user action in the browser (Playwright / browser subagent) against the local dev server and inspect the network request/response and console messages.
3. **DB after:** Run the exact same local DB query and compare every changed column to the expected value — and confirm no unrelated rows changed. (For GET changes, compare the rendered UI element tree / DOM values directly against seeded local DB rows.)
4. **Screen + logs:** Verify the UI updated (element tree / DOM + screenshot) and check both backend/container logs (`docker logs --since ...`) and client logs (`debugger-log-registry` / `device-logs` / browser console) for zero new 5xx, unhandled rejections, or warnings.

## Concurrency, replay, and failure proof (Risky)

When a change touches auth/permissions, payments/money, inventory/slots, settlement/payouts, webhooks, migrations, or shared stateful resources, one single-user click is not enough. Prove every applicable case against the local stack before marking the check passed:

1. **Parallel race:** Fire 10 to 20 concurrent requests at the contested action using `xargs -P`, a small Node/Go/Python runner, or a parallel test. Record status-code counts and final DB/cache rows. Confirm only the valid count committed and no balance, quota, or slot went negative or duplicated.
2. **Idempotency & replay:** Replay the exact same request, webhook payload, or queue event twice (sequentially and concurrently). Confirm local DB rows show one effect and no duplicate charge, payout, or side effect.
3. **Stale or tampered input:** Send a wrong-user/expired token, stale version/etag, or client-altered amount/state. Confirm the server rejects it and DB rows do not change.
4. **Mid-flight interruption (stateful or multi-step flows):** Restart the owning container/service or drop/reconnect the client mid-flow. Confirm state recovers cleanly from the DB/cache.
5. **Kill-switch or migration on seeded data:** Toggle the relevant feature flag when gated, or run the migration on seeded non-empty rows (including nulls and legacy rows) and verify schema and row counts before and after.

## Evidence by layer

| The change | Evidence |
| --- | --- |
| **UI-to-DB flow** | Follow "UI-to-DB proof" above: DB before -> real app action + network log -> DB after -> screen tree/DOM + logs. |
| **Mutation (backend-only)** | Read local DB rows before. Run mutation through the real local endpoint. Read rows after. Compare changed columns to expected values and confirm unrelated rows did not change. |
| **GET endpoint** | Seed known local data. Call the endpoint (and via UI if wired). Compare response to DB rows field by field, including null and empty cases. |
| **Cache** | After a mutation, read through the cached path again: the new value must come back. Inspect the local Redis/Valkey key and TTL when set. |
| **Realtime / WebSockets** | Capture the published event on the client network/socket log or broker/outbox key and compare its payload to the expected shape. |
| **Queue / Worker** | Publish a message/job, confirm consumer processed it, verify the resulting DB row/side effect, and check worker logs for zero errors. |
| **Migration** | Schema before and after. Row counts and sample rows before and after. Run against seeded non-empty local data, not an empty table. |
| **Failure paths** | Send invalid input and read the error response. Send the same request twice and confirm DB rows show one effect. |
| **Concurrency / replay (Risky)** | Follow "Concurrency, replay, and failure proof" above with before/after local DB and cache counts. |
| **Contract (two repos / API boundary)** | Call the live local endpoint and compare the response to `contract.*` and client types before frontend build depends on it. |
| **Mobile screen** | Follow `mobile.md` in this folder: Argent element tree first, logs next, screenshot last. |
| **Web screen** | DOM/accessibility snapshot + console/network check first, screenshot last. |
| **CLI / script / library** | Run the real command/function on representative + edge-case inputs and record exit code, stdout/stderr, and any written files or DB state. |
| **Logs, for every change** | Read service/container logs and client logs for the time window of the check. A pass with a new 5xx, unhandled rejection, or new warning is a fail. Name older warnings as older. |

Seed data that the code did not shape: include a null, an old/legacy row, and an empty list where the change reads them.

## The gate

`~/.agents/skills/dev-flow/bin/gate <repo> <base>` runs static checks on committed branch files (auto-detecting JS/TS, Go, Python, Rust, Flutter, or a repo-local `.flow/gate`). If it exits 3 (unknown stack), run the repo's own typecheck, lint, and tests and include their output tail.

## The evidence file

One file per repo, in the task's run folder. One block per check:

```markdown
### <check, as written in checks.md>
Expected: <written before acting>
Action: <the command or the steps>
Actual: <what the system returned: DB rows, response, message, tree/DOM lines>
Result: pass | fail
```

End the file with:

```
Gate: <pass | fail>, <output tail>
Logs: clean | <what appeared>
Screenshots: <absolute paths or none>
Not verified: <platform not run, physical device, real webhooks, ...>
```

## Fix loop

A builder fixes a failed check and runs it again from the failed step. After 3 failed rounds on the same check, stop and report what was tried, with the evidence. A result that passes on one run and fails on the next is a bug to report.
