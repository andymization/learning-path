# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file, dependency-free static web app (GitHub Pages) for tracking LinkedIn Learning course completion, with certificate URLs as proof. Deployed at `andymization.github.io/learning-path/`. There is no build step, no package manager, no test suite, and no linter — the entire application lives in `index.html` (HTML + CSS + JS inline).

## Development workflow

There is no build/test/lint tooling in this repo. To work on it:

- Edit `index.html` directly.
- Preview by opening the file in a browser or serving the directory locally (e.g. `python3 -m http.server`), then visit `http://localhost:8000/index.html?year=2026`.
- To test owner (read+write) mode locally, append `#token=<GITHUB_PAT>` to the URL — this requires a real fine-grained GitHub PAT with contents read/write on this repo, since writes go straight to the GitHub Contents API (see below).
- There is no CI. Verify changes manually in the browser before committing.

## Architecture

**No backend.** Persistence is done entirely through the GitHub Contents API committing directly to the `main` branch of this repo — the git history *is* the database. Course completions show up as commits like `5/8 done (2026)` (see `saveState()` in `index.html`).

**Two data files per year, loaded independently:**
- `courses-YYYY.json` — static course catalog (blocks → courses, with title/duration/hours/level/url/excelRow). Edited manually/uploaded, never written by the app.
- `state-YYYY.json` — dynamic progress state (`{ updatedAt, courses: { <courseId>: { completedAt, cert } } }`). Written by the app via the GitHub API when the owner checks off a course or adds a certificate URL.

**Owner vs. viewer mode**, determined entirely client-side:
- A GitHub PAT passed as `#token=<PAT>` in the URL hash is stored in `localStorage` (`lernpfad-gh-token`) and makes the session "owner" (`isOwner = true`): checkboxes are clickable, certificate URLs editable, and `saveState()` PUTs the updated `state-YYYY.json` (base64-encoded, with the existing file's `sha` for the update) straight to the GitHub Contents API.
- Without a token, the session is read-only "viewer" mode: data is fetched anonymously via `raw.githubusercontent.com` instead of the authenticated `api.github.com/repos/.../contents/...` endpoint (used for both courses and state files when a token is present, so an owner always sees the latest committed content, bypassing any CDN cache on the raw URL).

**Multi-year support:** `detectYears()` lists the repo root via the GitHub API/contents endpoint and regex-matches `courses-(\d{4})\.json` to discover available years (falls back to the current year if the listing fails, e.g. for unauthenticated rate-limited requests). The `?year=` query param selects the active year; `?nav=top|bottom` controls where the year-switcher buttons render (`renderYearNav()`). Adding a new year is just uploading a new `courses-YYYY.json` — no code change needed.

**i18n:** All UI strings live in the `i18n` object (`de`/`en`) near the top of the `<script>` block, accessed via the `t(key, ...args)` helper. Language is auto-detected from `navigator.language`, overridable via the DE/EN buttons, and persisted in `localStorage` (`lernpfad-lang`). Course titles/blocks themselves are defined per-language directly inside `courses-YYYY.json` (`title.de` / `title.en`).

**Rendering flow:** `init()` → detect language/token/year → `loadCourses()` + `loadState()` (both year-scoped, both with the authenticated/unauthenticated fetch branching described above) → `renderCourses()` builds the DOM from `coursesData` → `applyToDom()` overlays completion/cert state from `currentState` → `updateStats()` updates the progress bar/stats. `toggleCourse()` and `saveCert()` mutate `currentState` in place and call `saveState()` to persist.

## Conventions

- Keep everything in `index.html` — this project intentionally has no build pipeline or bundler; do not introduce one without discussion.
- `state-YYYY.json` is generated/committed by the app itself; avoid hand-editing it except for corrections, and preserve its shape (`updatedAt`, `courses: { id: { completedAt, cert } }`).
- `courses-YYYY.json` entries carry an `excelRow` field for traceability back to the source "LinkedIn Course List" spreadsheet — keep it when adding/editing courses.
- `.nojekyll` must remain at the repo root so GitHub Pages serves the raw files as-is.
