# Prompt to continue this project in a new Claude session

Copy everything inside the box below and paste it as your first message, together with the repo link.

```
I'm continuing my project "Resume Tailor" from another Claude account.
Repo: https://github.com/RudraSharma3/Resume_tailor  (branch: claude/resume-tailor-tool)

Before doing anything:
1. Clone the repo and check out the branch claude/resume-tailor-tool.
2. Read HANDOFF.md fully (it has the full history, architecture, decisions and open issues), then CLAUDE.md, README.md and DEPLOY.md.
3. Install requirements and run the tests (python -m pytest -q) to confirm everything passes.
4. Then tell me in a few lines: what the project does, its current status, and the open issue from HANDOFF.md section 2.

Context: it's deployed on Render (free) with a Neon Postgres database, using Google Gemini's free tier
(LLM_PROVIDER=gemini). The last fix was for "Couldn't reach the Gemini API" on Render.

Rules: never fabricate resume data, keep the ATS score deterministic, don't commit secrets, run the tests
before every commit, push to claude/resume-tailor-tool (pushing redeploys the live site), and update
HANDOFF.md when you finish something.

Then wait for my next instruction. Here is what I want to do next:
<write your next request here, or delete this line>
```

Tips:

- In Claude Code (web or app), start a new session on this repository, then paste the prompt.
- On claude.ai chat without repo access, the new Claude can only read what you paste. Use Claude Code instead so it can read, test and push the code.
