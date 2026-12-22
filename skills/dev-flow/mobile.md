# Verify a mobile app with Argent

The mobile screen layer of `verify.md`. Read this whenever a check touches a mobile app (React Native, Expo, Flutter, native iOS, or native Android).

- **Driver:** Always use **Argent** (MCP tools `mcp__argent__*`, or `argent run <tool>` on the CLI).
- **Evidence folder:** `/tmp/dev-flow/<repo>/verify/` (or the task's run folder).

## 1. Pick the platform first (iOS vs Android)

Before booting or touching a device:

- If the repo supports both iOS and Android and the user has not specified which platform to test, **ask the user once: iOS simulator, Android emulator, or both?**
- Never target a physical device (`kind: "device"`) unless the user explicitly asks.
- Call `list-devices` to find an already-booted simulator (`platform: "ios"`, `kind: "simulator"`) or emulator (`platform: "android"`, `kind: "emulator"`).
- If none is booted for the chosen platform, pick an available device from `list-devices` and start it with `boot-device` (follow `argent-ios-simulator-setup` or `argent-android-emulator-setup` if booting hits issues).

## 2. Two limits of every driver

1. **Typing can report success and still lose characters** (behind first-run keyboard tips or in secure password fields). After you type, read the field back with `describe` and compare the value.
2. **Some system UI ignores synthetic taps** (such as iOS keyboard tips). Type one key to dismiss the tip, then clear the field and type again.

## 3. Screen procedure

1. **Preflight.** All of these must hold, or stop screen checks and report why:
   - Local backend / containers are up (verify health endpoint / `docker ps`). With the backend down, screens show network errors and no check means anything.
   - The app is running on the chosen simulator/emulator (`describe` shows the app's elements; otherwise launch it with `launch-app` or the project's dev command). For React Native / Expo, confirm Metro is serving on its port (usually `8081`).
   - If React Native / Hermes, attach the JS debugger with `debugger-connect` (`device_id` + Metro port) so `debugger-log-registry` and network capture work.
   If the local backend, containers, or native build needs starting/rebuilding and isn't safe to auto-start, ask the user.
2. **Load fresh code.** JS/Dart hot-reload handles script changes; reload (`debugger-reload-metro` / restart app) if the screen looks stale. Native code changes require rebuilding the app binary first.
3. **Reach the screen:** Prefer `open-url` with the app's deep-link scheme when one exists. Otherwise tap through using coordinates from the latest `describe` tree (`tap=(x,y)` or frame center) — never guess from pixels.
4. **Wait for ready** with `await-ui-element` (`condition: "visible"`, selecting by `identifier`/`testID` or `text` that only the loaded screen shows). A spinner, skeleton, or previous screen is not ready. Dismiss system permission dialogs first (or grant via `settings-permissions` when appropriate).
5. **Check by tree first.** Read `describe`: expected `testID`s and labels present, removed ones absent, values matching seeded local DB/API data. Text tree is exact and cheap; it is primary evidence.
6. **Check the logs:**
   - React Native / Expo: `debugger-log-registry` with `levels: ["error", "warning"]`.
   - Native / Flutter / Android crash checks: `device-logs-start` / `device-logs`.
   Clean means zero new errors and zero new warnings introduced by the change. Name pre-existing warnings as pre-existing.
7. **Screenshot last:** `screenshot` to `/tmp/dev-flow/<repo>/verify/<YYYYMMDD-HHMM>-<platform>-<slug>.png`. Read the image and inspect for truncated or overlapping text, wrong state, clipped edges, safe-area/inset collisions, or unreadable contrast. Capture dark mode too if colors or theme changed.
8. Repeat steps 3–7 for each affected screen, and for one neighboring screen that shares a modified component. If the user chose **both** iOS and Android, verify on both platforms and label screenshots with `<platform>`.

Done when: every check is confirmed by the tree, logs, or tests, and every affected screen has a screenshot path.

### Typing into fields

1. Tap the field (from the tree), then `keyboard` with `text` (`clear: true` to replace existing text).
2. Read the field back with `describe` and compare. If characters dropped, clear and type again once.
3. Secure (password) fields can drop characters: toggle show-password first if present, type, verify, then hide before taking screenshots; otherwise use `paste`.
4. Never put real secrets in `text`: use `{{secret:NAME}}` when available.

## 4. App-to-DB flows

Run the screen procedure, then drive the real flow against the local stack and confirm the result in the local database (not only on screen — two wrong screens can agree). Follow "UI-to-DB proof" in `verify.md`:

- Start `network-capture-start` before the action; inspect the app's actual call with `view-network-logs` and `view-network-request-details`.
- Query the local DB before and after the action to prove the write or read matches ground truth.
- For bad-network or offline checks, use Argent's `network-conditions`.

## 5. Gotchas

- Never call `stop-all-simulator-servers` or kill a shared Metro server (`stop-metro`) owned by another session.
- New or changed UI elements should have a `testID` / accessibility identifier so `describe` and `await-ui-element` are exact. Add one if missing on an element you must assert.
