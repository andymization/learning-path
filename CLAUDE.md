# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file, dependency-free static web app (GitHub Pages) for tracking LinkedIn Learning course completion, with certificate URLs as proof. Deployed at `andymization.github.io/learning-path/`. There is no build step, no package manager, no test suite, and no linter — the entire application lives in `index.html` (HTML + CSS + JS inline).

## Development workflow

There is no build/test/lint tooling in this repo. To work on it:

- Edit `index.html` directly.
- Preview by opening the file in a browser or serving the directory locally (e.g. `python3 -m http.server`), then visit `http://localhost:8000/index.html?year=2026`.
- **A local preview does not read the local JSON.** `REPO` is hardcoded (`const REPO = 'andymization/learning-path'`) and there is not a single relative `fetch()` in the file — course and state data always come from `api.github.com` or `raw.githubusercontent.com`, i.e. from what is *committed*. Editing `courses-2026.json` locally and reloading shows no change; that is not a broken edit. **And both read paths are pinned to `main`** — the raw URL spells it out (`.../${REPO}/main/${file}`) and the Contents API call carries no `?ref=`, so it serves the default branch. Committing a catalog change to a feature branch and pushing it therefore changes nothing in the preview either, which is the same symptom all over again.
- To test owner (read+write) mode locally, append `#token=<GITHUB_PAT>` to the URL — this requires a real fine-grained GitHub PAT with contents read/write on this repo, since writes go straight to the GitHub Contents API (see below).
- There is no CI. Verify changes manually in the browser before committing — but see the point above about *what* you are verifying against.

## Architecture

**No backend.** Persistence is done entirely through the GitHub Contents API committing directly to the `main` branch of this repo — the git history *is* the database. Course completions show up as commits like `5/8 done (2026)` (see `saveState()` in `index.html`).

**Two data files per year, loaded independently:**
- `courses-YYYY.json` — static course catalog. Edited manually/uploaded, never written by the app. The shape the existing files carry is:
  - root: `title` and `subtitle` as `{de, en}` objects, plus `source`, `year` and `blocks`
  - `blocks[]`: `id`, `icon`, `title` as `{de, en}`, and `courses`
  - `courses[]`: `id`, `title` (**a plain string, not** `{de, en}`), `duration`, `hours`, `level`, `url`, `platform`, `excelRow`

  Not all of those carry the same weight, and a blank page is debugged much
  faster knowing which is which. The grouping below is a guide, not a promise
  of completeness — `renderCourses()` interpolates most fields straight into
  `innerHTML`, so a field not named here most likely belongs to the third
  group.

  **Fatal if absent**: the container objects `coursesData.blocks`,
  `block.courses`, `coursesData.title`, `coursesData.subtitle` and
  `block.title`. `blocks` and `courses` throw first, in the totals loop at the
  top of `renderCourses()`, before any title is read. It is the objects that
  matter, not the language keys inside them — every read is `… [lang] || … .en`,
  so a missing `de` falls back to English silently and a missing `en` renders
  the literal `undefined`; neither crashes.
  Reached through `init()`, the throw happens inside
  `setLang()`, so `hideLoader()` at the end of `init()` is never called and
  the page hangs on the loading screen. Reached through `switchYear()` the
  loader is already gone, and the symptom is a half-rendered page still
  showing the previous year.

  **Fatal but quiet**, no error anywhere: a missing course `id` makes
  `card.dataset.id` the literal string `"undefined"` for every affected card,
  so they all share one state key — ticking one marks all of them done on the
  next render, and the `[data-id="undefined"]` lookups in `saveCert()` and
  `editCert()` always hit the first of them whichever was clicked. A missing
  `hours` makes `totalHours` `NaN` (the footer then reads `NaNh`), and
  `updateStats()` adds `parseFloat("undefined")` per done card, so the hours
  stat reads `NaN` too.

  **Renders the word `undefined`**, with no error: `block.icon`,
  `course.duration`, `course.level`, `course.platform` and `course.excelRow`.
  `course.url` is in this group too and is the one that bites —
  `href="undefined"` looks like a working "▶ Start" link until someone clicks
  it.

  **Guarded**: `coursesData.source` (`|| ''`). **Not read at all** by
  `index.html`, present for the reader rather than the code: `coursesData.year`
  and `block.id`. Keep them for consistency, but do not go looking there when
  something breaks.
- `state-YYYY.json` — dynamic progress state (`{ updatedAt, courses: { <courseId>: { completedAt, cert } } }`). Written by the app via the GitHub API when the owner checks off a course or adds a certificate URL. `loadState()` also still accepts a legacy shape, `{ completed: [<courseId>, …] }`, and converts it — **forcing `cert: null` on every entry**. A state file restored or hand-written in that old array form therefore loads looking perfectly fine and drops every certificate URL on the next save. That is one of two ways an ordinary-looking click destroys data; the other is in the loader section below.

**Owner vs. viewer mode**, determined entirely client-side:
- A GitHub PAT makes the session "owner" (`isOwner = true`): checkboxes are clickable, certificate URLs editable, and `saveState()` PUTs the updated `state-YYYY.json` (base64-encoded, with the existing file's `sha` for the update) straight to the GitHub Contents API.
- **`#token=<PAT>` in the URL hash is the only way in on a fresh browser.** There is an in-page field (`#tokenSection` / `tokenInput` / `saveTokenBtn()`), but it is `display:none` in the markup and gets un-hidden only from inside `saveState()`, which is itself reachable only once `isOwner` is already true. It is a re-entry path after a 401/403 cleared an accepted token, not a first login — do not send anyone to a field they cannot make appear.
- `init()` sets `isOwner` from `localStorage` alone, so clearing the hash logs nobody out, and the token is removed only when a write comes back 401/403 — otherwise it persists indefinitely. Nothing clears `window.location.hash` either, so a PAT handed over that way stays in the address bar, in the browser history, and in any URL copied from it afterwards.
- Without a token, the session is read-only "viewer" mode: course and state data are fetched anonymously via `raw.githubusercontent.com` instead of the authenticated `api.github.com/repos/.../contents/...` endpoint, which is used for both files when a token is present. (Not for cache reasons — the anonymous fetches already append `?t=${Date.now()}`, so the raw path is not stale either.) `detectYears()` is the exception: it hits the contents endpoint either way, with the token header only if there is one.
- **The branches do not fall back to one another**, and the two loaders fail differently — which matters more than it looks:
  - `loadCourses()` returns `null` on anything that is not an ok response, and its `try` also swallows a `JSON.parse` failure, so a committed-but-malformed catalog is indistinguishable from a missing one. Both show `⚠️ courses-YYYY.json not found`. So does a valid request made with an expired or revoked PAT, since the token is cleared only by a *write* returning 401/403 — and so does a plain transient failure, a secondary rate limit or a 5xx on that one fetch. Four causes, one message, and the file actually being absent is only one of them: check that the JSON parses, clear `lernpfad-gh-token`, and simply retry, before concluding anything.
  - `loadState()` never returns `null`. It falls through to `{ courses: {}, updatedAt: null }`, so a failed state fetch looks exactly like a fresh year with nothing completed. With a valid token, if the courses fetch succeeds and the state fetch does not — a secondary rate limit between the two calls is enough — the page renders every course as undone, and the next write PUTs that empty state over the real file with a `sha` fetched a moment earlier, so nothing conflicts and nothing errors. Every completion gone. A `if (!state)` guard cannot catch this; it never fires.

    **Any** write does it, not only a checkbox: `toggleCourse()`, `saveCert()` and `saveTokenBtn()` all call `saveState()`, the last one unconditionally right after storing the token. Pasting a fresh PAT into the re-entry field is therefore enough on its own, with no course touched. So the advice is not "don't tick anything" — it is reload before writing anything at all.

**Multi-year support:** `detectYears()` lists the repo root and regex-matches `courses-(\d{4})\.json` to discover available years, sorted **ascending**. Adding a new year is uploading a new `courses-YYYY.json` — no code change needed, provided the file carries the full shape above. Two edges worth knowing before touching the year logic:
- `?year=` is honoured only if that year was discovered (`availableYears.includes(urlYear)`). When the anonymous listing is rate-limited, `detectYears()` falls back to `[currentYear]`, and a shared `?year=2027` link then silently opens the current year instead.
- If the current year is not among the available years, `init()` picks `availableYears[0]` — the **oldest**, not the newest. In 2028 with only 2026 and 2027 present, the page opens on 2026.

`?nav=top|bottom` controls where the year-switcher buttons render (`renderYearNav()`), defaulting to `bottom`.

**i18n:** Most UI strings live in the `i18n` object (`de`/`en`) near the top of the `<script>` block, accessed via the `t(key, ...args)` helper. Language is auto-detected from `navigator.language`, overridable via the DE/EN buttons, and persisted in `localStorage` (`lernpfad-lang`). Not everything is in there, so an audit that stops at the `i18n` object is
incomplete — and the most visible omission is not in the script at all. The
loader label `Learning Path wird geladen…` is static markup, so **every
visitor gets it in German**, for at least the 2800 ms of `minDisplay`,
whatever `lang` says. `<html lang="de">` is just as
permanent: `setLang()` never touches `document.documentElement`, so the
declared document language stays German for an English visitor's whole
session — which screen readers, hyphenation and browser translate prompts all
go by. (`<title>` is *not* in this group: `renderCourses()` overwrites it
from the catalog on every render.) The other hardcoded strings: the
`GitHub Token...` placeholder on `tokenInput`, the
`⚠️ courses-${year}.json not found` message (in both `init()` and
`switchYear()`), `'⚠️ ' + e.message` in `saveState()`, the `📋 Excel #`
badge, and `title="Certificate"` on the medal link in `updateBadge()` — a
tooltip, so it is easy to miss by eye and not at all by a screen reader.

**Rendering flow:** `init()` — an IIFE at the very end of the `<script>` block (`(async function init() { … })();`), so there is no `window.onload` and nothing calls it by name — detects language, token and year, then calls `loadCourses()` + `loadState()` (both year-scoped, both with the authenticated/unauthenticated fetch branching described above) and finally `setLang(lang)`. **`setLang()` is what renders** — it runs `renderCourses()` → `applyToDom()` → `updateStats()` → `showLastUpdate()`. It looks like a mere language setter sitting at the end of `init()`; removing or moving it leaves the page empty once the loader disappears. `switchYear()` is the second entry into the same sequence and has to stay in step with it. `toggleCourse()` and `saveCert()` mutate `currentState` in place and call `saveState()` to persist.

## Conventions

- Keep everything in `index.html` — this project intentionally has no build pipeline or bundler; do not introduce one without discussion.
- `state-YYYY.json` is generated/committed by the app itself; avoid hand-editing it except for corrections, and preserve its shape (`updatedAt`, `courses: { id: { completedAt, cert } }`). **Close any open tab of the app first.** `saveState()` re-fetches only the file's `sha`, never its content, and PUTs the tab's in-memory `currentState` wholesale — so the next checkbox click in a stale tab overwrites a correction made in the web editor, and because the `sha` is fresh there is no conflict and no error to notice.
- `courses-YYYY.json` entries carry an `excelRow` field for traceability back to the source "LinkedIn Course List" spreadsheet — keep it when adding/editing courses.
- The platform badge is rendered from `course.platform` on the card itself, but `renderProof()` hardcodes `'LinkedIn Learning'` for the completed-course line, behind a guard that is always true (`card.closest('.course-card')` — `card` *is* the card, and `closest()` matches the element itself). `editCert()` hardcodes the same literal. Both are English, so this is not a translation gap; it is a field that is documented, filled in both catalogs, and ignored by two of the three places that show it. Adding a non-LinkedIn course would surface it.
- `.nojekyll` must remain at the repo root so GitHub Pages serves the raw files as-is.
