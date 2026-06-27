# Handy — Automated Review Guidelines

> The rulebook for the `@claude` PR review bot
> (`.github/workflows/claude-review.yml`). Keep it in sync with `AGENTS.md`
> (architecture + code style) and the PR template checklist.

Review the **diff of the pull request only**. Prioritize findings top-to-bottom:
correctness and privacy first, style nits last. Cite every finding as
`path:line`. Do **not** restate what the mechanical CI gates already enforce
(ESLint, Prettier, `cargo fmt`, the i18n translation-consistency check,
`cargo test`) — reference the gate instead and move on.

Handy is a Tauri 2.x app: a Rust backend (`src-tauri/`) and a React/TypeScript
frontend (`src/`), bridged by Tauri commands/events and the generated
`src/bindings.ts`.

## 1. Privacy & the offline guarantee (highest priority)

Handy's core promise is that **audio and transcripts never leave the machine**.
Treat any change that could break that as **NEEDS-CHANGES**:

- New network calls (`reqwest`/`fetch`/sockets/telemetry) that send audio,
  transcripts, settings, or usage data anywhere. Model/VAD downloads from the
  documented blob host and explicit update checks are the only expected egress —
  anything else must be called out.
- Logging or persisting raw audio or full transcript text outside the user's
  history store, especially at non-debug log levels.
- Writing recordings/transcripts to world-readable temp paths or leaking them
  through the clipboard/paste path beyond the active target.

## 2. Rust correctness & safety

In the backend (`src-tauri/`), especially the audio pipeline
(`audio_toolkit/`, `managers/audio.rs`, `managers/transcription.rs`, `vad/`),
shortcut/overlay/signal paths, and Tauri command handlers, flag:

- `unwrap()`/`expect()`/`panic!`/indexing that can panic on runtime input
  (device changes, missing model, malformed audio, absent settings). AGENTS.md
  requires explicit error handling — avoid `unwrap` in production paths. A panic
  in a Tauri command or audio thread is a user-visible failure.
- `unsafe` blocks: justify the invariant; flag any that can be avoided.
- Real-time audio callbacks: avoid blocking, allocation-heavy, or lock-holding
  work inside `cpal` callbacks / the capture loop where it can cause dropouts.
- Concurrency: data races and lock-ordering across managers and Tauri `State`,
  `Arc<Mutex>`/`RwLock` held across `.await` or across a blocking call,
  channels that can deadlock or drop, and shared state mutated without
  synchronization.
- Resource lifetime: audio streams/devices, model handles, and overlay windows
  released on stop/error; no leak on the cancel path.

## 3. Cross-platform behaviour (macOS / Windows / Linux)

Handy ships on all three; much code is platform-gated. Flag:

- `#[cfg(...)]` / `cfg!` branches added for one OS without the matching arm for
  the others (or an explicit, documented no-op), so a path silently breaks on an
  untested platform.
- Hardcoded paths/separators, shell assumptions, or permission flows that only
  hold on one OS (macOS accessibility, Linux Wayland/GTK-layer-shell overlay,
  Windows code signing).
- Acceleration backends (Metal/Vulkan/OpenBLAS) assumed present.

## 4. Tauri IPC / API compatibility

Backend and frontend are coupled through commands, events, and the generated
bindings. Call out breaking changes explicitly:

- Changed Tauri command names, signatures, or return/arg shapes without the
  matching frontend update; stale `src/bindings.ts` (regenerated via
  tauri-specta — a hand-edit or a drift from the Rust signature is a bug).
- Event name/payload changes not mirrored on both sides.
- Settings-store schema/key changes that break reading existing persisted
  settings (migration or default needed), and CLI flag changes that diverge from
  the AGENTS.md "CLI Parameters" contract.

## 5. Frontend correctness (React / TypeScript)

- Strict TypeScript: flag new `any`, unsafe casts, or non-null assertions that
  hide a real undefined (AGENTS.md: avoid `any`).
- Hooks: missing/incorrect dependency arrays, conditional hooks, state updates
  that loop or race; effects that subscribe to Tauri events without cleanup.
- Zustand settings store: updates that drop fields or desync from the persisted
  backend store.
- i18n: user-facing strings must go through i18next (`t('...')`), not hardcoded
  JSX text — ESLint enforces this, so only flag cases it would miss (e.g. a
  string built dynamically or passed as a prop).

## 6. Tests

- New behavior or a bug fix in Rust should come with a `cargo test` (a bug fix
  should add a test that would have failed before). Flag untested new logic in
  the backend, especially error/edge paths in the audio/transcription pipeline.
- Frontend logic with non-trivial behavior should have Playwright/unit coverage
  where the project already tests similarly.

## 7. Commit / PR metadata

- PR title and commits follow Conventional Commits (`feat|fix|docs|refactor|
  chore|...`), message focused on _why_ not _what_ (AGENTS.md).
- The PR description fills in the required sections of
  `.github/PULL_REQUEST_TEMPLATE.md` — including the AI-Assistance disclosure and
  "Human Written Description". Flag a template-shaped-but-empty or
  generic-summary description, and remember Handy is under a feature freeze
  (new features need prior Discussion support).

## 8. Style (lowest priority)

Defer formatting and lint to ESLint, Prettier, and `cargo fmt` — do **not**
restate their findings. `cargo clippy` is a local convention (not a CI gate), so
you may note a clear clippy-class issue, but keep it low priority. Otherwise
comment only on what linters can't catch: unclear naming, poor structure, or
comments that drift from the surrounding file's idiom.

## Output format

- **Inline comments** on the specific changed lines, each naming the concern and
  a concrete fix.
- **One summary comment**: a one-line overall assessment, a prioritized findings
  list (sections 1–4 first), and an explicit **PASS** / **NEEDS-CHANGES**
  verdict. Keep it scannable. Do not modify code or push commits.