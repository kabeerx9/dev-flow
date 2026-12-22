# dev-flow

A portable, multi-model engineering loop for AI coding agents (Antigravity, Claude Code, Codex).

## What is included

- **`skills/dev-flow`**: Full 5-stage engineering workflow:
  - **Lanes (`Fast` / `Standard` / `Risky`)** so small UI fixes stay fast while migrations, auth, payments, and concurrency get full rigor.
  - **Multi-party sealed `think-first`** in Stage 1 (User + Coordinator + Codex + optional Advisor like `Gemini Carbon (High)` in Antigravity), showing a diff-only comparison table at reveal.
  - **Cross-family Codex code review** (`codex exec review`) with conditional Round 2.
  - **Real verification** (`verify.md` + `mobile.md`): local-stack UI-to-DB proof, Risky concurrency/replay/tampered-input checks, Playwright/browser verification for web, and **Argent** verification for iOS simulators & Android emulators.
  - **Auto-detecting static gate** (`bin/gate`) for JS/TS, Go, Python, Rust, Flutter, or repo-local `.flow/gate`.
- **`skills/think-first`**: Standalone seal-ask-compare-merge design loop for any chat without needing lanes or subagents.

## Install

```bash
npx skills add kabeerx9/dev-flow
```

Or copy `skills/dev-flow` and `skills/think-first` into `~/.agents/skills/`.

## Prerequisites

- **Codex CLI (`codex`)**: required for cross-family sealed advice and diff review.
- **Argent MCP** (optional): required when verifying mobile apps (React Native, Expo, Flutter, iOS, Android) via `mobile.md`.
- **Customize models:** edit `skills/dev-flow/roles.json` for your preferred builder, QA, advisor, and reviewer models.
