# Instructions for Claude working on this repo

Read **HANDOFF.md** before doing anything. It has the full history, architecture, current status and next steps.

Rules:

- **Never invent resume content.** No fabricated numbers, skills, employers or titles, in code, prompts or test fixtures that model real output. The honesty checks in `guards.py` must stay on.
- The ATS score is computed by `ats.py`, never by the AI. Keep it deterministic.
- Keep the plain HTML/CSS/JS frontend (no build step) and the strict CSP: no inline `<script>`.
- Every non-GET `/api/*` call needs the header `X-Requested-With: fetch`; every resume route must check ownership.
- Never commit secrets. The repo is public; keys live in Render's Environment settings or a local `.env`.
- Run `python -m pytest -q` before committing; all tests must pass. Add tests for new behavior.
- Work on branch `claude/resume-tailor-tool` (Render deploys from it; pushing redeploys the live site).
- Update HANDOFF.md (status, open issues, commit list) when you finish a piece of work.
