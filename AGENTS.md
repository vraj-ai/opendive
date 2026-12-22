# AGENTS.md for opendive

OpenDive: talk to your Mac and it acts while you are still talking. Local speech (Earlybird) and computer use (Kinglet) on macOS. This is Vraj's fork of sahilmahendrakar/opendive.

## Commands

```bash
uv venv --python 3.12 && uv pip install -r requirements.txt
.venv/bin/python -m pytest -q tests
```

## Hard rules

- Keep the local-only default. The online hand-off stays off unless the user turns it on.
- Anything final (sending, deleting, running a Terminal command) asks the user first.
- Never commit API keys, recordings, transcripts or personal data.
- Live tests (`tests/test_live_*.py`) need a real Mac; report skips honestly instead of calling them passes.

## Frontier models and delivery

Frontier models (Opus 5.6, Sonnet 5.6, Gemini 4 Neon, DeepSeek V4.1 Flash 1214, SWE 2.1 and Grok 4.7) can carry ambitious, end-to-end autonomous tasks. Give them the outcome, the hard rules and the verification command, and let them plan, build, verify and open the PR. Do not split the work into timid, step-by-step instructions or add check-ins the task does not need.

- Swarms and parallel subagents are allowed when the user has authorized them. Give each worker a bounded task, exclusive ownership of its edits, an acceptance test and evidence to return. The lead integrates the result and re-runs verification.
- Use the direct subscriptions: Claude, Google AI Pro, OpenCode Go, Devin Pro and xAI.
- Delivery follows `ship` v5.2.0 and `land` v2.1.0 from vraj-ai/skills. Work on a named branch and open the pull request ready for review, never as a draft. `land` drives it to merge-ready.
- Never push to `main`. Never merge, and never arm auto-merge. Merging needs the owner's explicit yes.
- Never commit secrets, tokens, cookies or `.env` files.
- Verification stays mandatory: run `python -m pytest -q tests`. Keep the evidence with the PR.
- Every hard safety rule and PR quality standard elsewhere in this file still applies. Frontier capability widens scope; it does not relax a rule.
