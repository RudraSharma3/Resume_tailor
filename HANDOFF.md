# Resume Tailor: project handoff

Everything a new person (or a new Claude session) needs to continue this project without the original conversation. Read this fully before changing code.

Last updated: 2026-12-15 · Branch: `claude/resume-tailor-tool` (it is the repo's default branch) · Tests: 52 passing

---

## 1. What the owner asked for

The owner is a job seeker who wanted one tool that does all of this:

1. **Tailor a resume to a job description (JD).** The resume can be in any format (PDF, DOCX, TXT, Markdown, LaTeX).
2. **Give an ATS score** for the uploaded resume against the uploaded JD.
3. **Add missing JD keywords** and rewrite bullets in Google's **X-Y-Z formula** ("Accomplished [X] as measured by [Y] by doing [Z]"), **only where true. No fake data**, ever.
4. **Act as a senior recruiter (10+ years):** match score out of 100 plus the **top 5 missing keywords** needed to pass ATS filters.
5. **Tailor in iterations with a live preview**, showing each phase's ATS score (e.g. 50 → 70 → 80). It must look natural, not fake; **82-85 is "good to go"**.
6. **Keep prompting**: the owner gives more instructions between iterations.
7. **At the end, list 5 things that would change the score** (e.g. "add these 2 keywords → 85"). The owner confirms which ones they can honestly claim. Then the tool **asks for their `.tex` file, edits it**, and the owner pastes it into **Overleaf**.

Later requests, all done:

- **Host it online, not only on localhost**, protected so only people the owner approves can use it ("access approval from admin").
- **Free AI option**: the owner's Anthropic account ran out of API credit, so **Google Gemini (free tier)** was added as an alternative provider.
- This handoff document, so a different Claude account can continue.

## 2. Current status

**Working and tested (52 automated tests, plus browser checks with Playwright):**

- Upload/parse PDF, DOCX, TXT, MD, RTF, TEX; paste text or full `.tex`.
- Deterministic ATS score (0-100) with breakdown; recruiter review; iterative tailoring with live diff preview and a score chart; metric questions; honesty checks; score levers with exact projected scores; confirm/decline claims; LaTeX rewrite with compile checks.
- Accounts with admin approval, per-user isolation, daily AI cap, CSRF/security headers.
- SQLite (local) and Postgres (hosted) storage, both tested; Postgres auto-reconnect tested.
- Claude and Gemini providers. The Gemini HTTP client was tested against Google's real endpoint (got a real "API key not valid" reply with a fake key), so TLS and request routing work.

**Deployed:** the owner deployed on **Render** (free web service) with a **Neon** free Postgres database, following `DEPLOY.md`. Admin login works.

**Open issue being worked on when this handoff was written:**

- On Render, the first Gemini attempt showed **"Couldn't reach the Gemini API"** (a network-level failure). Diagnosis: the Gemini client used plain `urllib`, whose default CA path is empty on some hosted Pythons, so HTTPS failed. **Fix pushed in commit `8930e61`**: `gemini.ssl_context()` now finds certificates like the Anthropic SDK does (SSL_CERT_FILE/DIR, then the OS trust store via `truststore`, then `certifi`). The same commit added an **Admin → "Test AI connection"** button and logs failed AI steps.
- **Not yet confirmed on Render.** Next step: owner redeploys, clicks *Test AI connection*, then runs an analysis. If it still fails, the error message now includes the underlying reason; also check Render → Logs for `AI step failed`.

**Never tested against a live model** (no API key was available while building): the real quality of prompts/outputs from Claude and Gemini. The request formats are verified (Claude via the real SDK with a mock transport; Gemini via the official SDK's field names plus a real endpoint call). The first real runs may reveal prompt or output problems to fix.

## 3. How it works (architecture)

Python 3.10+ · FastAPI · plain HTML/CSS/JS (no build step) · server-sent events (SSE) for live progress.

```
run.py                      local launcher (127.0.0.1, single-user "local mode", opens browser)
resume_tailor/
  config.py                 env settings (model, target band 82-85, data dir, DATABASE_URL)
  parsers.py                PDF/DOCX/TXT/RTF/TEX -> text; LaTeX -> "## section / ### entry / - bullet" text
  resume_struct.py          sections, bullets, contact info, years of experience from date ranges, degree
  lexicon.py                skills list, synonyms, action verbs, section-heading aliases
  keywords.py               Keyword/JDProfile models; matching (synonyms, plurals, acronyms, case rules);
                            offline JD keyword extractor (used when no AI key)
  ats.py                    DETERMINISTIC ATS SCORE (see below)
  whatif.py                 score levers: simulate each change on a copy of features and re-score
  guards.py                 honesty checks (numbers, keyword evidence, placeholders) + LaTeX validation
  prompts.py                system prompts: JD profile, normalize, recruiter, tailor (with phases), tex
  llm.py                    AI layer: provider switch, Claude calls, Gemini dispatch, error messages,
                            per-user usage guard hook (ContextVar `call_guard`), admin `check()`
  gemini.py                 Gemini REST client (urllib): model auto-pick, free-tier fallback, retries
  engine.py                 Session model + DB store, analyze, iterations, confirm, revert, manual edit, LaTeX
  auth.py                   accounts, admin approval, scrypt hashes, sessions, rate limits, daily AI cap,
                            optional ntfy/Discord/Slack notification on new access requests
  db.py                     SQLite or Postgres (same SQL with ? placeholders), one locked connection
  server.py                 FastAPI routes, auth dependencies, SSE streaming, security middleware
  static/                   index.html + app.js (tool), login.html/js, admin.html/js, styles.css
tests/                      pytest; AI is mocked (fake_llm fixture in conftest.py)
render.yaml, Dockerfile     deployment (Render Blueprint; Dockerfile untested, for other hosts)
DEPLOY.md, README.md        user-facing setup docs
```

### The ATS score (`ats.py`), the core design decision

The score is **computed by code, not by the AI**, so the same text always gets the same score, and the iteration-to-iteration changes are real. Components (max points):

| Component | Max | Rule |
|---|---|---|
| Keyword match | 55 | weighted JD keyword coverage. Weight = importance (required 3 / preferred 2 / nice 1) × category factor (hard skill/tool/cert 1.0, domain 0.8, responsibility 0.6, soft skill 0.5). Found in experience/summary = full credit; only in skills list = 0.85 |
| Job title | 8 | target title's core words found in one line |
| Impact | 12 | share of bullets with real numbers; full marks at 60% |
| Bullet strength | 7 | starts with action verb, no weak opener, 6-38 words |
| Sections & contact | 8 | email, phone, link, experience/education/skills sections |
| Requirements | 6 | years of experience vs JD minimum; degree if required |
| Readability | 4 | 300-1100 words, no first person, no garbled characters |
| Penalty | up to -10 | keyword used >6 times, skills list >45 items, 9-word phrases copied from the JD |

Calibration on the sample: untailored ≈ 55, well tailored ≈ 80-88. `score_band()`: <60 "Likely filtered out", <75 "Borderline", <82 "Competitive", ≤88 "Good to go", higher "check it still reads naturally". `display_score` rounds half up (matches JS `Math.round`).

### The honesty rules (`guards.py` + prompts), non-negotiable

- **Numbers:** any number in a new version that isn't in the original resume, the user's answers, user-written edits or their own `.tex` is flagged (`unverified_number`), and the next iteration is told to remove it. Years and amounts are handled carefully (`$2,000` is not treated as a year).
- **Keywords:** the AI must return an `evidence_quote` from the original resume or verified facts for each keyword it adds; quotes are verified; unsupported new JD keywords are flagged (`unverified_skill`).
- **Declined keywords** (owner said "I don't have this") are never suggested again and are flagged/removed if they appear.
- **Placeholders** like `[X%]` are flagged; the AI must ask a `metric_question` instead.
- **LaTeX:** the preamble is restored if the AI changes it; checks for balanced braces, matching environments, undefined `\resume*`/`\cv*` macros, unescaped `% & $ #`.

### Tailoring flow (`engine.py`)

- **Analyze:** AI extracts a JD keyword profile and normalizes the resume text into markdown-like structure (rejected if it changes more than 8% of words or adds numbers), scores v0, and runs the recruiter review.
- **Iterations** go through phases in order: `alignment` → `impact` (X-Y-Z bullets) → `polish` → then `refine`/`custom` (user instructions). `apply_confirmed` runs first whenever the user has newly confirmed skills.
- **Auto mode** stops when the score is ≥ 82 with no flags, after 2 iterations with <1 point gain (plateau), or at max iterations (4).
- **Metric questions:** answers become "verified facts"; answering `skip` means "no reliable number, don't ask again".
- **Score levers:** `whatif.analyze` simulates each lever (add keyword, show keyword in context, title, impact, bullets, sections, remove penalty), ranks by gain, and builds greedy bundles to reach 82 and 85. Keyword levers need the user's confirmation plus optional "where I used it" context, which becomes evidence.
- **LaTeX:** AI rewrites the user's `.tex` body to match the current version; the result is re-scored from its text and validated.

### Accounts & security (`auth.py`, `server.py`)

- **Local mode:** `python run.py` binds 127.0.0.1 and sets `RESUME_TAILOR_LOCAL=1`; with no `ADMIN_EMAIL`, there's no sign-in (single user id `local`).
- **Hosted:** `ADMIN_EMAIL` + `ADMIN_PASSWORD` (12+ chars) are required, otherwise every route returns 503 (fails closed). The admin account is created/updated at startup; changing the password revokes the admin's sessions.
- **Users:** register → `pending` → admin approves → `approved`. Other statuses: `rejected`, `blocked` (blocked deletes sessions). Delete removes the user's resumes too.
- **Sessions:** random token, sha256-hashed in DB, HttpOnly cookie `rt_session`, 30 days, `SameSite=Lax`, `Secure` on HTTPS.
- **CSRF:** every non-GET `/api/*` request must send `X-Requested-With: fetch`.
- **Rate limits** (in memory): 6 failed logins per email or 20 per IP per 15 min; 5 registrations per IP per hour.
- **Isolation:** each resume session has an `owner_id`; other users (including the admin) get 404.
- **AI cap:** `AI_DAILY_LIMIT` (default 40) calls/day per non-admin user, counted in `ai_usage` via `llm.call_guard`, which is propagated into worker threads with `contextvars.copy_context()`.
- **Headers:** CSP (`script-src 'self'`, so no inline scripts), X-Frame-Options DENY, nosniff, HSTS on HTTPS, `no-store` on the API.

### AI providers (`llm.py`, `gemini.py`)

- `provider()`: `LLM_PROVIDER` env (`gemini`/`anthropic`) wins; otherwise Claude if an Anthropic key is present, else Gemini if `GEMINI_API_KEY` is set.
- **Claude:** model `claude-opus-5-5` (override with `RESUME_TAILOR_MODEL`). Streaming, adaptive thinking, `output_config.effort`, `output_config.format` JSON schema, prompt caching on the JD + original resume block, server-side refusal fallback (`fallbacks: "default"`, beta `server-side-fallback-2026-07-01`; disabled automatically if the API rejects it). Clear message when the account is out of credit.
- **Gemini:** REST `v1beta` with header `x-goog-api-key`. Sends `responseJsonSchema` (our JSON schema as-is) and falls back to OpenAPI-style `responseSchema` on a 400. With no `GEMINI_MODEL`, it lists models and ranks Flash models (full before lite, newest version, stable before preview), skips models whose 429 says `limit: 0` (not on the free tier), and retries other 429s/5xx with the server's `retryDelay`.
- **Privacy:** the UI shows a note that Google's free tier may use submitted data to improve its products.

### API routes (all `/api/*` need sign-in except auth, health and config)

`/api/health`, `/api/auth/{config,register,login,logout}`, `/api/me`, `/api/admin/users` (+ `/{id}/status`, `DELETE /{id}`), `/api/admin/ai-check`, `/api/sessions`, `/api/session` (create), `/api/session/{sid}` (GET/DELETE), `/analyze` (SSE), `/iterate` (SSE, `mode` single|auto), `/version/{n}?compare=prev|original|none`, `/revert`, `/edit`, `/recruiter` (SSE), `/levers`, `/confirm`, `/tex` (SSE), `/tex/download`, `/resume/download`, `/api/extract`.

SSE events: `status`, `iteration`, `done`, `error`. A per-session lock prevents overlapping steps (returns 409/an error event).

## 4. Environment variables

| Variable | Purpose |
|---|---|
| `ANTHROPIC_API_KEY` | Claude key (paid, prepaid credits) |
| `GEMINI_API_KEY` | Gemini key (free tier) from aistudio.google.com |
| `LLM_PROVIDER` | `gemini` or `anthropic` (needed if both keys are set) |
| `GEMINI_MODEL` | pin a Gemini model; empty = auto-pick |
| `RESUME_TAILOR_MODEL` | Claude model id (default `claude-opus-5-5`) |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | admin login; required when hosted (password 12+ chars) |
| `DATABASE_URL` | Postgres URL (Neon); empty = SQLite in `data/` |
| `AI_DAILY_LIMIT` | AI calls/day per approved user (default 40, 0 = unlimited) |
| `ALLOW_SIGNUP` | `0` hides "Request access" |
| `NOTIFY_WEBHOOK_URL` | ntfy/Discord/Slack URL pinged on new access requests |
| `RESUME_TAILOR_TARGET_MIN/MAX` | target band (82/85) |
| `RESUME_TAILOR_MAX_ITERATIONS` | auto-tailor cap (4) |
| `RESUME_TAILOR_LOCAL` | set by `run.py`; single-user mode when no admin is configured |

Secrets live only in Render's Environment settings or a local `.env` (git-ignored). **Never commit keys.** The repo is public.

## 5. How to run and test

```bash
pip install -r requirements.txt
python run.py                      # local, no sign-in, http://127.0.0.1:8000
pip install pytest httpx && python -m pytest -q
TEST_DATABASE_URL=postgresql://... python -m pytest -q   # run the same tests on Postgres
```

Hosted start command (Render): `uvicorn resume_tailor.server:app --host 0.0.0.0 --port $PORT --proxy-headers --forwarded-allow-ips "*"`.

Testing notes:

- `tests/conftest.py` gives each test a fresh SQLite DB and local mode. Use the `accounts` fixture (in `test_auth.py`) for hosted mode.
- `fake_llm` replaces every AI call with deterministic edits on the sample resume.
- Test clients must send the header `X-Requested-With: fetch`.
- For UI checks, run the server with the fake LLM (see how `fake_llm.__wrapped__(MonkeyPatch())` is used) and drive it with Playwright.

## 6. Decisions already made (don't re-litigate without the owner)

- **Deterministic score**, not AI-generated, so progress is real and reproducible.
- **No fabrication**: ask the user for numbers; flag anything unverified.
- **Target band 82-85**; auto mode stops there so the resume stays natural.
- **Render + Neon, not Vercel**: Vercel functions can't keep state or run multi-minute requests.
- **Admin-approval access model** with a per-user daily AI cap.
- **Plain HTML/JS frontend, no build step**: simple to deploy and modify.
- Claude is the default when its key exists; Gemini is the free alternative.

## 7. Known gaps and ideas for next steps

1. **Confirm the Gemini fix on Render** (Admin → Test AI connection). Then run a real end-to-end session and tune prompts based on actual outputs.
2. Real-model quality is unverified: check that JD keyword extraction, X-Y-Z rewrites and the `.tex` editing behave well on a real resume and template.
3. The Render free plan sleeps after ~15 min idle (first load ~1 min).
4. Login rate limits are in memory, so they reset on restart. Fine for one instance.
5. The Dockerfile has never been built (no Docker daemon was available).
6. No PDF output: the owner compiles in Overleaf. A DOCX/PDF export could be added if asked.
7. No email notifications for approvals (only the optional webhook to the admin).

## 8. Commit history

- `fd8af31` Resume Tailor core: ATS scoring, honest iterative tailoring, LaTeX editing
- `cdbef8f` Accounts with admin approval; free Render + Neon deployment
- `b3d833b` Free Google Gemini provider
- `8930e61` Gemini HTTPS fix on hosted Python; admin "Test AI connection"
- `a43bfd2` HANDOFF.md, CLAUDE.md, PROMPT.md for continuing in a new session
